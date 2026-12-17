# Logging

## Values

Before the first ArgoCD sync, you should review the configuration values and change them if needed.

## Secrets

In this project, we use ESO and OpenBao to store sensitive information.

The following secrets are needed and should be available in the vault:
- `secret/logging/vmui` with keys `username` and `password`
