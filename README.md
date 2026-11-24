# llmgateway

A Gin service built from the [ginctl2](https://github.com/JCCGGKS/ginctl2) skeleton.

- Module: `llmgateway`
- Service: `llmgateway`

## Run

1. Set `mysql.database` in `etc/config_<env>.yaml` (the skeleton ships a
   `gin_scaffold` placeholder — replace it with your own database name).
2. Create the schema:
   `mysql -u app -p <db> < migrations/001_create_users.sql`
3. Start the service:
   `go run .` (defaults to `etc/config_dev.yaml`)
   `go run . -f etc/config_test.yaml`
   `go run . -f etc/config_prod.yaml` (requires `AUTH_JWTSECRET`)

Redis is optional: the service starts with a warning when Redis is unavailable.
