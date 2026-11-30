
```bash
mc alias set localminio http://localhost:9000 MINIO_ROOT_USER MINIO_ROOT_PASSWORD

mc admin user list localminio
mc admin group list localminio
mc admin policy list localminio

mc admin user add localminio test TestPass123
mc admin policy attach localminio readwrite --user test
mc admin user info localminio test
```

## Scope

These examples use the MinIO Client (`mc`) to configure an alias and inspect or manage users, groups, and policies on a MinIO deployment.

## Before running the examples

- Replace the endpoint and credentials with values for your own MinIO environment.
- Treat the sample username and password in the commands as demonstration values only; do not reuse them in a real deployment.
- Prefer least-privilege policies and avoid granting broad access unless it is required.
- Run administrative commands only with an account authorized to manage the target MinIO server.

The command examples above are retained as originally documented.
