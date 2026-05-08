# Snippetbox

A web application for creating and sharing text snippets, built while following [*Let's Go*](https://lets-go.alexedwards.net/) by Alex Edwards. Includes the book's end-of-chapter exercises.

## What it does

- Create, view, and share text snippets with configurable expiry
- User accounts with signup, login, and password management
- Session-based authentication backed by MySQL
- HTTPS with TLS 1.3 and secure session cookies
- CSRF protection and security headers

## Stack

- **Language:** Go
- **Router:** [httprouter](https://github.com/julienschmidt/httprouter) + [alice](https://github.com/justinas/alice) middleware chains
- **Database:** MySQL (via `database/sql`)
- **Sessions:** [SCS](https://github.com/alexedwards/scs) with MySQL store
- **Templates:** `html/template` with caching
- **Forms:** [go-playground/form](https://github.com/go-playground/form)

## Running locally

**Prerequisites:** Go 1.21+, MySQL

1. Create the database and user (see the book's setup instructions for the schema).

2. Generate TLS certificates:
   ```
   go run /usr/local/go/src/crypto/tls/generate_cert.go --rsa-bits=2048 --host=localhost
   mv cert.pem tls/ && mv key.pem tls/
   ```

3. Run the server:
   ```
   go run ./cmd/web -dsn="web:pass@/snippetbox?parseTime=true"
   ```
   The app listens on `https://localhost:4000` by default.

**Flags:**

| Flag      | Default                              | Description          |
|-----------|--------------------------------------|----------------------|
| `-addr`   | `:4000`                              | HTTP network address |
| `-dsn`    | `web:pass@/snippetbox?parseTime=true`| MySQL DSN            |
| `-debug`  | `false`                              | Enable debug mode    |

## Tests

```
go test ./...
```
