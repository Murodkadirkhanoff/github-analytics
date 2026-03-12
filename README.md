# GitHub Analytics API Endpoints

A REST API for tracking and analyzing GitHub user statistics.

---

## Health & Debug

| Method | URL | Action |
|--------|-----|--------|
| GET | `/v1/healthcheck` | Show application health and version information |
| GET | `/debug/vars` | Display application runtime metrics |

---

## GitHub Users Tracking

| Method | URL | Action |
|--------|-----|--------|
| GET | `/v1/users` | List all tracked GitHub users |
| POST | `/v1/users` | Track a new GitHub user |
| GET | `/v1/users/:username` | Show analytics of a specific GitHub user |
| PATCH | `/v1/users/:username` | Refresh analytics for a specific GitHub user |
| DELETE | `/v1/users/:username` | Stop tracking a specific GitHub user |

---

## GitHub Repositories & Languages

| Method | URL | Action |
|--------|-----|--------|
| GET | `/v1/users/:username/repos` | List all repositories of a GitHub user |
| GET | `/v1/users/:username/languages` | Show programming language distribution of user’s repos |
| GET | `/v1/users/:username/analytics` | Show aggregated analytics (total stars, forks, top language, most starred repo, repo count) |

---

## User Authentication & Account Management

| Method | URL | Action |
|--------|-----|--------|
| POST | `/v1/auth/register` | Register a new application user |
| PUT | `/v1/users/activated` | Activate a specific user account |
| PUT | `/v1/users/password` | Update password for a specific user |
| POST | `/v1/tokens/authentication` | Generate a new authentication token (JWT) |
| POST | `/v1/tokens/password-reset` | Generate a new password-reset token |

---

## Notes

1. `:username` path param → GitHub username.
2. `/v1/users/:username/analytics` → main analytics summary (stars, forks, top language, repo count, most starred repo).
3. `/v1/users/:username/repos` and `/languages` → additional data endpoints, used to calculate user analytics.
4. `/v1/healthcheck` and `/debug/vars` → internal monitoring and production readiness endpoints.