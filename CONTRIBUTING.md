# Contributing to Pincho

Guidelines for submitting quality bug reports and feature requests.

## Before submitting

### Search existing issues

Check if the issue already exists. Add comments or reactions to existing issues instead of creating duplicates.

### Select the correct channel

| Type | Destination |
|------|-------------|
| Bug reports | This repository ([Bug template](https://gitlab.com/pincho-app/community/-/issues/new?issuable_template=Bug)) |
| Feature requests | This repository ([Feature template](https://gitlab.com/pincho-app/community/-/issues/new?issuable_template=Feature)) |
| Security issues | security@pincho.app — do not create public issues |
| Account issues | support@pincho.app |
| General questions | [Help documentation](https://pincho.app/help) |

## Bug reports

Use the [Bug Report template](https://gitlab.com/pincho-app/community/-/issues/new?issuable_template=Bug).

### Required

1. **Description** — What failed, when it started, frequency of occurrence
2. **Reproduction steps** — Exact sequence to trigger the bug
3. **Expected vs actual** — What should happen vs what does happen
4. **Environment** — Platform (iOS/Android/Web), OS version, app version, device model
5. **Evidence** — Screenshots, error messages, logs (redact sensitive data)

### Example reproduction steps

```
1. Open app
2. Navigate to Settings → API Tokens
3. Tap "Create token"
4. Result: App crashes
```

### Do not include

- Passwords, API tokens, or personal data
- Multiple unrelated bugs in one issue
- Feature requests (separate template)

## Feature requests

Use the [Feature Request template](https://gitlab.com/pincho-app/community/-/issues/new?issuable_template=Feature).

### Required

1. **Problem/use case** — What you're trying to accomplish and why current solutions are inadequate
2. **Proposed solution** — How you envision it working
3. **Impact** — Who benefits and how many users this affects

### Optional

- Examples from other products
- Alternative approaches considered
- Current workarounds

## Writing guidelines

- **Be specific** — "App crashes on iOS 17 when creating token" not "the app crashes"
- **Be concise** — Focus on essential details
- **Use markdown** — Code blocks for errors, lists for steps

## Response timeline

| Type | Response |
|------|----------|
| Bug reports | 2-3 business days |
| Feature requests | Monthly review |
| Security issues | Immediate (via email) |

## Triage process

1. Issue labeled and categorized
2. Additional information requested if needed
3. Priority assessed based on impact, alignment, and feasibility
4. Status updates provided on changes

## Code of conduct

- Assume good intent
- Provide constructive feedback
- One issue per submission

Harassment, spam, and disclosure of private information will result in issue deletion.

## Contact

- **Documentation**: [pincho.app/help](https://pincho.app/help)
- **Support**: support@pincho.app
