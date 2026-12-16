# app-search-engine

Virtual (module-less) application descriptor for the search engine infrastructure capability.

## Modules

This application declares no backend modules.

## UI Modules

This application declares no UI modules.

## Dependencies

This application has no dependencies on other applications.

## Purpose

Represents an OpenSearch-compatible search engine as an **abstract capability**, not a specific product, so alternative providers can satisfy it. Minimum supported OpenSearch-compatible version: `>=3.0.0` (as in `platform-lsp`). Dependents must use the abstract name `app-search-engine` consistently.

This is a module-less (virtual) application descriptor. It exists only for registration,
entitlement state and dependency validation in mgr-applications and mgr-tenant-entitlements.
It does not deploy, provision or health-check anything, and it carries no connection
settings, credentials or environment-specific configuration. Deployment and provisioning
stay with the platform pipelines and `platform-lsp`.

## Usage

A standard application declares the dependency in its application template:

```json
"dependencies": [
  { "name": "app-search-engine", "version": "^1.0.0" }
]
```

Bootstrap order: register this descriptor, make it available for the tenant or environment,
then entitle the dependent applications.

## Versioning

The version of this application follows the same scheme as `app-sidecar`
(`1.0.0-SNAPSHOT` on `snapshot`, `X.Y.Z` on release branches). It is the version of the
descriptor itself and is **not** the version of the infrastructure. The minimum supported
infrastructure version is stated above and mirrors `platform-lsp/platform-descriptor.json`.
Increase the major version when the platform minimum changes in an incompatible way.
