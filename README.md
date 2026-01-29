# Shared Actions

Reusable GitHub Actions workflows used across the pyth-network GitHub Organization.
These workflows are referenced by organization-wide repository rulesets.

## Available Workflows

### 📝 AI Gatekeeper (`ai-gatekeeper.yaml`)

Enforces **human** review requirements for AI-generated pull requests. This workflow prevents self-approval scenarios
where the person who requested AI assistance is the sole approver of the resulting PR.
