# Repotoire

Repotoire is a local-first Flutter score viewer for existing PDF sheet music. The long-term source of truth is a private GitHub repository with plain YAML metadata and append-only PDF versions.

## Current Implementation State

This repository contains the MVP foundation and first offline milestone:

- Domain model for scores, versions, artists, sync state, local operations, and conflicts.
- Import size policy: `<=1MB` normal, `1-20MB` warning, `>20MB` rejected.
- Repository path contract for `library.yml`, `artists/<id>.yml`, and `scores/<id>/...`.
- Drift schema for the local read model.
- Offline library UI skeleton with search/filter surfaces and PDF viewer screen.
- GitHub Git Database API client boundary for future pull/push sync.
- Semantic 3-way merge logic for score metadata.

This workspace uses `mise.toml` with Flutter 3.22.1 because that is the version available in the local mise Flutter plugin during setup. The dependencies are pinned to versions compatible with Dart 3.4.1. To verify the project:

```sh
mise x -- flutter pub get
mise x -- dart run build_runner build --delete-conflicting-outputs
mise x -- flutter analyze
mise x -- flutter test
mise x -- flutter run
```

## MVP Scope

The first shippable milestone is offline-only:

1. Import a PDF into local storage.
2. Register score metadata in SQLite.
3. List/search/filter the library.
4. Open cached PDFs in the viewer.
5. Logically delete scores with `deleted_at`.

GitHub auth, pull sync, push sync, and conflict UI are intentionally separated behind interfaces so they can be implemented without changing the local feature surfaces.

## GitHub Integration Implementation Policy

The GitHub integration must provide a non-engineer-friendly onboarding experience without requiring users to create or copy a Personal Access Token (PAT), while keeping the product deployable without an application server.

### Required user experience

- A user only needs a GitHub account and the app's initial GitHub authorization flow.
- The app opens GitHub's authorization page and uses Device Flow; users do not manually issue, paste, or manage tokens.
- After authorization, the app discovers or creates the user's Repotoire repository and starts using it without requiring Git concepts or repository URL configuration.
- Access and refresh tokens are stored in the platform secure storage and refreshed or re-authorized by the app as needed.

### Architectural constraints

- GitHub is the remote source of truth; user-owned GitHub repository storage is the default model.
- The mobile/desktop client calls GitHub APIs directly. An application backend is not required for the initial product.
- The OAuth client identifier is public configuration and may be bundled with the client. No client secret, PAT, or GitHub private key may be embedded in the app.
- The GitHub API client must attach the stored access token to every authenticated request and handle expiration, revocation, rate limits, and authorization failures explicitly.
- Repository creation and repository selection are app flows, not setup steps delegated to the user.

### Permission and product trade-offs

- The initial serverless implementation may use a GitHub OAuth App with Device Flow, but the requested scopes must be kept as narrow as the repository operations allow.
- A GitHub App is preferred when repository-level, fine-grained permissions are required, provided its credentials can be handled without putting a private key in the client.
- A centrally owned repository containing all users' data is out of scope for the serverless client-only design because it requires server-side credentials and multi-user data isolation.
- GitHub organization policies, SSO, email verification, and administrator approval may still require user or administrator action; the app must show actionable guidance for these cases.

This policy is the acceptance criterion for future GitHub auth, repository provisioning, sync, and settings work. The current MVP does not yet implement these flows; the existing GitHub classes are only the initial integration boundary.
