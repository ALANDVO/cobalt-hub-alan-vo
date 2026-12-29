# Changelog

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint
### Fixed
- Frontend test suite: fixed Auth Hook mock (added setToken/clearToken) and Toast Hook test (direct store access to avoid renderHook staleness)
- All 7 frontend tests and 33 backend tests now pass

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.0.1] - 2026-10-29

### Added
- `/api/ready` readiness endpoint for container orchestration (Kubernetes/docker health checks)

### Fixed
- Missing `vite.svg` favicon in frontend public directory

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-20

### Added
- Initial release of Cobalt Hub
- FastAPI backend with REST API for compression operations
- React + TypeScript + Vite frontend with compression playground
- Deterministic compression engine (10 algorithms, 3 strategies)
- Token estimation using tiktoken
- SQLite persistence for compression history and audit log
- OIDC authentication with Keycloak (PKCE, state, nonce)
- Role-based access control (viewer, operator, admin)
- Demo mode for local development without Keycloak
- Docker Compose with backend, frontend, and Keycloak
- Comprehensive README with API reference and evaluation guide
- Portfolio metadata (portfolio.json)

### Compression Algorithms
- **Conservative**: Trim whitespace only
- **Balanced**: Type-aware optimization (JSON minify, code minify, log summarize)
- **Aggressive**: All transformations combined
- **Individual**: trim_whitespace, remove_comments, minify_json, minify_code, log_summarize, deduplicate, semantic_merge

### Security
- JWT validation via JWKS with RS256
- Issuer, audience, and expiry verification
- PKCE enforcement for SPA flow
- HttpOnly cookie alternative documented
- Demo mode explicitly opt-in, localhost-bound

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
