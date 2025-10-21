---
## Branching Strategy

- `main`: Production deployment (Google Cloud)
- `dev`: Staging/integration deployment (Render)
- `feature/xyz`: Branches for new features/tasks

## Deployment Flow

1. PR from `feature/xyz` → `dev`
2. PR requires:
   - Linked GitHub Issue
   - Code review
   - Screenshots/video for UI changes
   - Test evidence
3. Auto-deploy `dev` to Render
4. Merge `dev` → `main` triggers production deployment (Google Cloud)
---
---
## Environment Configuration

Use `.env` for dev:
- Store `.env` secrets securely on Render/Google Cloud.
- Never push `.env` to the repository.
---
---
## Issue Management

- All work starts with a GitHub Issue.
- Labels help categorize tasks:
  - `dev`, `meeting`, `infra`, `bug`, `epic`
- Milestones organize deliverables by date/sprint.
- Issues must be linked in PRs for traceability.
---
---
# Security, Privacy & Ethics

## Authentication
- JWT with access + refresh tokens
- Session expiry: 1 hour

## Privacy
- Minimal PII collected (only email/username)
- Support for pseudonyms
- Weekly encrypted backups

## Threat Sketch
| Threat | Mitigation |
|--------|------------|
| Token Hijacking | HTTPS only, rotate tokens |
| Data Leak | Encrypt data at rest & in transit |
| Account Takeover | Strong password policy, lockout on brute force |

## Ethics
- Full transparency in data collection
- Consent required before data usage
- Allow deletion of user accounts
---