# sai-auth

Authentication and authorization service for the [saiSET](https://github.com/saiset-co) ecosystem, written in Go and built on [sai-service](https://github.com/saiset-co/sai-service).

The service manages users, roles and reference tokens. A calling service submits the token, service name, HTTP method, path and request parameters to a verification endpoint. Authorization checks combine inherited roles with constraints on the requested data.

## Capabilities

- Login by username or email, access and refresh tokens, token refresh and logout.
- User and role management, including role assignment and inheritance.
- Permission matching by microservice, HTTP method and path.
- Required and restricted request parameters, including values derived from the user profile.
- A reusable Go authentication provider for services built with sai-service.
- An administration interface and documented HTTP routes.

## Architecture

| Component | Responsibility |
| --- | --- |
| [cmd/main.go](cmd/main.go) | Service construction, dependency wiring and HTTP routes |
| [internal/handlers](internal/handlers) | Authentication, user and role HTTP handlers |
| [internal/service](internal/service) | Authentication lifecycle, role management and permission compilation |
| [internal/repository](internal/repository) | Repository contracts and role persistence adapter |
| [internal/storage](internal/storage) | User and token persistence adapters, plus Redis implementations |
| [pkg/providers](pkg/providers) | Authentication provider for other Go services |
| [pkg/middleware](pkg/middleware) | Optional Redis-backed per-user rate limiting |
| [types](types) | Configuration and request/response types |

The current executable uses the configured SAI Storage HTTP client for users, roles and tokens. Token records include compiled permissions. Although Redis implementations exist in the repository, the entry point selects `NewMongoTokenRepository()`; Redis is not the active token store in this wiring.

The rate-limit middleware also requires explicit integration. Its presence in the source and configuration template does not mean it is registered by the current entry point.

## Run locally

Requirements:

- Go 1.24.2 or later, as declared in [go.mod](go.mod).
- A reachable [sai-storage](https://github.com/saiset-co/sai-storage) service with its database configured.
- Make and `envsubst` for local configuration generation, or Docker with Docker Compose for a container deployment.

```sh
git clone https://github.com/saiset-co/sai-auth.git
cd sai-auth
cp .env.example .env
```

Edit `.env` before starting. Set the storage URL and credentials, choose the incoming authentication provider, and replace the example credentials. For local execution, use a storage URL reachable from the host. For containers, the default `http://sai-storage:8080` expects that service on the `sai-network` Docker network.

### Docker Compose

```sh
docker compose up -d --build
docker compose ps
docker compose logs -f sai-auth
```

This repository's [docker-compose.yml](docker-compose.yml) starts **sai-auth only**. Storage and its database must be provisioned separately.

With the example environment, the container listens on port 8080 and is published on host port 8082:

- Health: `http://localhost:8082/health`
- API documentation: `http://localhost:8082/docs`

The health and documentation endpoints depend on their corresponding configuration flags.

### Go process

```sh
go mod download
make config
go run ./cmd
```

The local process uses `SERVER_PORT`, which is 8080 in the example environment. Choose a different port if another local service already uses it. After editing `.env`, regenerate `config.yml` with `make config`.

## HTTP API

Routes are registered in [cmd/main.go](cmd/main.go).

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/auth/login` | Authenticate and return user, tokens and permissions |
| POST | `/api/v1/auth/refresh` | Replace a token pair |
| POST | `/api/v1/auth/logout` | Invalidate the supplied access token's record |
| GET | `/api/v1/auth/me` | Return the current user and permissions |
| POST | `/api/v1/auth/verify` | Verify a token and a requested operation |
| GET, POST, PUT, DELETE | `/api/v1/users/` | Manage users |
| POST | `/api/v1/users/assign-roles` | Assign roles |
| POST | `/api/v1/users/remove-roles` | Remove roles |
| GET, POST, PUT, DELETE | `/api/v1/roles/` | Manage roles |
| GET | `/api/v1/roles/permissions` | Inspect compiled role permissions |
| POST | `/api/v1/roles/permissions` | Test a user's permissions against an operation |

### Login

Use the `user` field for either a username or an email address:

```sh
curl -X POST http://localhost:8082/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"user":"example-user","password":"replace-with-your-password"}'
```

An ordinary active user needs an assigned role to log in. The superuser is exempt from that role requirement.

### Verify an operation

```sh
curl -X POST http://localhost:8082/api/v1/auth/verify \
  -H 'Content-Type: application/json' \
  -d '{
    "token": "replace-with-access-token",
    "microservice": "sai-storage",
    "method": "GET",
    "path": "/api/v1/documents",
    "request_params": {
      "collection": "reports",
      "filter": {"author_id": "user_123"}
    }
  }'
```

The response includes `allowed`, `user_id` and, when applicable, `modified_params` or a reason for denial. A successful HTTP response alone is not an authorization decision; the caller must check `allowed`.

## Permission model

Example permission object within a role:

```json
{
  "microservice": "sai-storage",
  "method": "GET",
  "path": "/api/v1/documents",
  "required_params": [
    {"param": "collection", "value": "reports"},
    {"param": "filter.author_id", "value": "$.internal_id"}
  ],
  "restricted_params": []
}
```

During compilation, `$.internal_id` is resolved from the user record. A request must then include the required parameters with values satisfying the compiled rules.

- `value` expresses a single value; `"*"` accepts any present value.
- `any_value` and `all_values` express alternative and array-value constraints.
- `$.data.<field>` can resolve values from user profile data.
- Active parent roles are collected recursively, with an inheritance-depth limit.
- Restricted parameters are checked before required parameters.

These checks apply to the operation submitted for verification. The calling application remains responsible for enforcing the decision and using the checked parameters when accessing data. See [permission_service.go](internal/service/permission_service.go) for the matching and merging rules.

## Integrate with sai-service

Register the exported provider after initializing the service:

```go
import (
    "github.com/saiset-co/sai-auth/pkg/providers"
    "github.com/saiset-co/sai-service/sai"
)

provider := providers.NewSaiAuthProvider(
    "my-service",
    "http://sai-auth:8080",
)
if err := sai.RegisterAuthProvider("sai-auth", provider); err != nil {
    return err
}
```

The snippet belongs inside a function that returns an error. Enable the corresponding middleware in the service configuration:

```yaml
middlewares:
  enabled: true
  auth:
    enabled: true
    weight: 70
    params:
      provider: sai-auth
```

The provider accepts `Authorization: Bearer <token>` and `Authorization: Token <token>`. It calls the verification endpoint and stores the returned user ID and parameters in the request context.

## Configuration and bootstrap

[.env.example](.env.example) and [config.template.yml](config.template.yml) define the supported environment setup. Access-token lifetime, refresh-token lifetime and bcrypt cost are configurable.

When the user store is empty, the current verifier grants bootstrap access; the first created user becomes a superuser. Complete this bootstrap in a controlled environment before exposing the service to application users.

The current verification path bypasses ordinary permission checks for superusers. The `super_user.allowed_ips` configuration field is not enforced in that path.

The example environment enables request-header and request-body logging. Configure those settings to avoid recording passwords and tokens in a deployed service.

## Development

```sh
go build ./cmd
go vet ./...
```

Related projects: [sai-service](https://github.com/saiset-co/sai-service), [sai-storage](https://github.com/saiset-co/sai-storage), [sai-crud](https://github.com/saiset-co/sai-crud).

