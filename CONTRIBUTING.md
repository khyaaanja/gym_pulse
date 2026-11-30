# Gympulse - Contributing Guide

Welcome! This guide explains the GitHub repository management setup so contributors can easily understand how the project is maintained.

---

## 🛡️ Code Review & Ownership

**CODEOWNERS** (`/.github/CODEOWNERS`) requires review from `@khyaaanja` for changes to:

- Critical configuration files (`Dockerfile`, `.github/`)
- Authentication (`src/lib/auth/`)
- Payment systems (`src/services/payments/`)
- Environment configuration (`src/config/env.ts`)
- Prisma migrations (`/prisma/migrations/`)

All pull requests touching these files require approval from the code owner.

---

## 🔄 Automated Dependency Updates

**Dependabot** (`.github/dependabot.yml`) automatically creates pull requests for:

- **npm packages**: Weekly updates for minor/patch versions
- **GitHub Actions**: Weekly updates for action versions
- **Docker images**: Weekly base image updates

Dependabot PRs are limited to 10 open at a time, with a 7-day cooldown before new releases are offered.

---

## ✅ CI/CD Pipeline

**GitHub Actions** (`.github/workflows/ci.yml`) runs on every push and pull request to `main`:

| Job | Purpose |
|-----|---------|
| `lint-and-type` | Runs lint, typecheck, and tests |
| `build` | Builds the Next.js app (requires lint-and-type to pass) |

**Optional**: Deploy to Vercel is commented out—uncomment and configure `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` when ready.

---

## 🛠️ Security Advisory Allowlist

**Audit allowlist** (`.github/audit-allowlist.json`) tracks high/critical npm advisories that are accepted on purpose. Each entry includes:

- Advisory ID
- Affected package
- Reason for acceptance
- Expiry date (`until`)

After the `until` date passes, CI will fail again, forcing a re-evaluation decision.

---

## 📦 How to Contribute

1. **Fork** the repository and create a branch from `main`
2. **Make your changes** following the project's code style
3. **Run local CI**: `npm run lint && npm run typecheck && npm run test`
4. **Open a Pull Request** — it will trigger the CI pipeline automatically
5. **Address review feedback** — code owners will be requested for relevant files
6. **Merge** once CI passes and approvals are granted

---

## 🔍 Need Help?

- Check the [GitHub Actions](https://github.com/khyaaanja/gym_pulse/actions) tab for CI status
- Review [Dependabot alerts](https://github.com/khyaaanja/gym_pulse/security/dependabot) for dependency updates
- See [CODEOWNERS](https://github.com/khyaaanja/gym_pulse/blob/main/.github/CODEOWNERS) for review requirements

---

*Last updated: The audit allowlist expires `2026-11-30`. Re-evaluate accepted advisories after this date.*