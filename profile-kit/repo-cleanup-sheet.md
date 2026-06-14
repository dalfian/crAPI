# Repo Cleanup Sheet

Decisions for every repo I can see, with reasoning. **Recommend-only** — you
action these in the UI. Nothing here is destructive until *you* click.

Legend: 🟢 Keep · 🟡 Archive (read-only, reversible) · 🔴 Delete (irreversible)
· 🔒 stays private

| Repo | Visibility | Call | Why |
|---|---|---|---|
| `crapi` | — | 🟢 **Keep + polish** | Security-relevant (OWASP vulnerable API). Add description/topics, pin it. Your best public "security" signal today. |
| `SmartHotel360-Website` | public | 🟡 **Archive or delete** | "Imported from Azure DevOps Demo Generator" — not your work, dilutes the profile. Archive if you want the history; delete if not. |
| `CICD-Demo` | public | 🟡 **Archive, or rebuild** | A bare demo with no README. Either archive it, or turn it into a real *secure* CI/CD example (then it supports your DevSecOps story). |
| `shinoda` | private 🔒 | 🟢 Keep private | Personal site — fine private. Make public only if it's portfolio-quality and secret-free. |
| `shinoda.cloud` | private 🔒 | 🟢 Keep private | Same as above. Consider consolidating the three `shinoda*` repos into one. |
| `shinoda2026` | private 🔒 | 🟢 Keep / consolidate | Looks like a newer iteration. Three near-identical site repos is clutter even when private — fold into one. |
| `webapp` | private 🔒 | 🔴 **Delete** | ~1 KB, effectively empty. No history worth keeping. |
| `MY_RUST_PROJECT` | private 🔒 | 🔴 **Delete** (or rename + build) | Empty scaffold with a shouty placeholder name. Either delete, or restart it as a real, well-named Rust project you'd show off. |
| `hello-world` | private 🔒 | 🔴 **Delete** | "My first repository." Classic tutorial leftover. Nothing to lose. |

## Before you flip ANY private repo to public

Run this in the repo and confirm it's clean — disclosure is irreversible:

```bash
# quick secret sweep (install gitleaks first, or use GitHub secret scanning)
gitleaks detect --source . --no-banner
# and eyeball for stray creds:
git grep -iE "api[_-]?key|secret|password|token|BEGIN .*PRIVATE KEY" $(git rev-list --all) | head
```

If anything shows up, do **not** just delete the file — it stays in history.
Rotate the credential and scrub history (or start a fresh repo) instead.

## Net effect

You go from "8 mostly-private/abandoned repos + 2 throwaway public demos" to a
**small, intentional set**: a polished security repo, 1–2 real projects, and a
clean personal-site repo — fronted by a strong profile README. That's the
difference between "made an account" and "practitioner."
