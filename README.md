# Workspace Proxy Certs

## Table of Contents

- [Purpose](#purpose)
- [Files](#files)
- [Consumption](#consumption)
- [Security Note](#security-note)

## Purpose

Publishable certificate artifacts and proxy domain catalog for Workspace global
proxy custom domains.

## Files

- `domains.yml` - importable Workspace proxy domain catalog.
- `certs/<domain>/fullchain.pem` - public certificate chain.
- `certs/<domain>/privkey.pem` - private key used by the proxy.

## Consumption

Import all configured domains with:

```bash
ws global service proxy config domain import https://raw.githubusercontent.com/marcomc/workspace-proxy-certs/main/domains.yml
```

## Security Note

If `privkey.pem` is public, treat the certificate as exposed.
