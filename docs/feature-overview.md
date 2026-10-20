# Closed User Groups: Feature Set and Basic Functionality

## Purpose

The `closedusergroups` extension adds role/group-based access control for content delivery in CoreMedia Blueprint.
It allows editors to configure who may access content, while runtime services enforce these rules across CAE, Headless, and Search.

In short:

- Studio manages CUG metadata.
- Shared runtime logic resolves required authorities.
- Delivery/search layers enforce visibility for authenticated users.

## Feature Set

### 1. Editorial configuration in Studio

Editors can configure access restrictions through Studio forms:

- Folder-level allowed authority groups via `localSettings.accessAllowedAuthorities`.
- User profile authority mapping via `profileExtensions.properties.authorities`.
- Gated content UI fields on teasables:
  - `localSettings.gatedContent.enabled`
  - `localSettings.gatedContent.form`
  - `localSettings.gatedContent.ctaText`

This keeps access setup in regular editorial workflows.

### 2. Shared authority resolution strategy

`closedusergroup-shared` contains the reusable `CUGAuthorityStrategy`.

It:

- Reads configured authorities from folder metadata.
- Normalizes/matches role names.
- Falls back up the folder hierarchy if no local CUG setting exists.

This provides consistent access decisions across channels.

### 3. CAE enforcement

`closedusergroup-cae` enforces CUG rules in page delivery:

- Visibility validator for linkable content.
- Request interceptor for page/navigation/content authorization checks.
- Unauthorized handling via page-model rewrite using `cug-conversion-channel`.
- Solr filter provider integration to include only authorized/public content.

### 4. Headless enforcement

`closedusergroup-headless-server` applies CUG filtering in headless delivery:

- Registers a filter predicate for content visibility.
- Adds context extractor/interceptor wiring to provide `authorities` context.
- Uses the same authority model as CAE for consistent behavior.

### 5. Search/index support

`closedusergroup-caefeeder` enriches indexed documents:

- Populates a `requiredRoles` field during feeding.
- Supports role-aware search filtering downstream.

### 6. Preview support for test personas

`closedusergroup-preview-cae` adds preview-time test-context authentication behavior:

- Extracts authorities from test user profile context.
- Creates a Spring Security authentication context for preview requests.

This helps validate CUG behavior in editorial preview scenarios.

## Module Overview

The extension is composed of these modules:

- `closedusergroup-shared`: core CUG authority strategy and shared configuration.
- `closedusergroup-server`: content model/document type extension for folder properties.
- `closedusergroup-cae`: CAE runtime enforcement and search filtering integration.
- `closedusergroup-preview-cae`: preview/test-context auth support.
- `closedusergroup-headless-server`: headless predicate/context integration.
- `closedusergroup-caefeeder`: search feed enrichment (`requiredRoles`).
- `apps/studio-client`: Studio forms/plugins for editor configuration.

## Basic Runtime Flow

```mermaid
flowchart TD
    A[Request targets content] --> B[Resolve applicable CUG authorities from folder settings]
    B --> C[Resolve user authorities from authentication/context]
    C --> D{Required vs granted authorities match?}
    D -- Yes --> E[Deliver content and include in indexing]
    D -- No --> F[Filter content or redirect/deny request]
```

1. A request targets content (CAE page/navigation or headless content query).
2. Runtime determines applicable CUG authorities from folder settings.
3. User authorities are resolved from authentication/context.
4. The access predicate compares required vs granted authorities.
5. If authorized, content is delivered/indexed normally.
6. If unauthorized, content is filtered or request handling redirects/denies according to integration.


## Practical Notes

- The extension handles authorization, not identity management.
- Identity/group source remains external (for example SSO/IdP), then mapped into authorities.
- Public content remains accessible when no required authorities are configured.
- Group naming conventions should be kept consistent between Studio data and runtime authentication.

