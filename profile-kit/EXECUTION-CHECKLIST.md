# Execution Checklist

Work top to bottom. Total time ~30 minutes. Items marked **[UI]** have no API —
you do them in the browser. Items marked **[me]** are things I can do directly in
a scoped session.

---

## 1. Profile README — biggest win (~10 min) **[UI]**

1. Create a **new public repo named exactly `dalfian`** (same as your username).
   GitHub shows a hint: *"You found a secret! dalfian/dalfian is a special repo…"*
2. Add a file `README.md`.
3. Paste the contents of `profile-README.md` from this kit.
4. Replace every `<placeholder>` with real info. Delete sections that don't fit.
5. Commit. Visit https://github.com/dalfian — it now renders your README.

## 2. Profile metadata (~5 min) **[UI]**

Go to https://github.com/settings/profile:

- **Name:** Dody Alfian
- **Bio (one line, this shows in search & hovercards):**
  `DevSecOps & cloud security engineer — building and securing systems.`
- **Company / Location / Website / LinkedIn:** fill in.
- **Profile photo:** a clear headshot or a clean monogram. The default avatar
  reads as "inactive account."

## 3. Pinned repositories (~2 min) **[UI]**

On https://github.com/dalfian → **"Customize your pins"**. Pin up to 6, best first.
Right now your strongest public candidates are thin — so prioritise:

1. `crapi` (after adding the description/topics from `repo-metadata.md`)
2. Your best original project once it's presentable
3. Fill remaining slots only with repos you're not embarrassed by

> Empty pins are better than pinning `hello-world`. Quality over count.

## 4. Clean up the clutter (~8 min) **[UI]**

Follow `repo-cleanup-sheet.md`. For each **Archive**: repo → Settings → bottom →
*Archive this repository* (reversible, read-only, removes it from active noise).
For each **Delete**: Settings → bottom → *Delete* (irreversible — only the truly
worthless ones). **Do not** make any private repo public until you've confirmed
it has no secrets.

## 5. Add descriptions + topics to kept repos (~5 min) **[UI]**

For each repo you keep, open it → **About** (gear icon, top-right) → set the
**Description** and **Topics** from `repo-metadata.md`. Topics make you findable
and signal focus areas at a glance.

## 6. Add READMEs to kept repos (varies) **[UI / me where in scope]**

Templates are in `repo-readmes/`. A repo with no README looks abandoned even if
it isn't. I can commit these directly only for repos in this session's scope
(`crapi`); for the rest, paste from the templates.

---

## Optional, higher-effort signals (do later)

- **Pin a write-up.** One short blog post or repo write-up of something you
  hardened/found beats ten one-liner repos for a security audience.
- **Contribute upstream.** A merged PR to a security tool (Trivy, Semgrep rules,
  an OWASP project) is the strongest "techie + security" signal there is.
- **Enable security features** on repos you own: Settings → Code security →
  Dependabot alerts + secret scanning. Practising what you preach is visible.
- **Consistency over bursts.** A steady contribution graph reads as "active
  practitioner." You don't need to grind — just don't go dark for months.
