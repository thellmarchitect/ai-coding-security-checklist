# The AI Coding Security Checklist

**Run this before you ship anything an AI helped build.**

For engineers and teams shipping AI-generated code — Claude Code, Cursor, Copilot, Lovable, Replit, v0, Bolt, and the rest. It doesn't matter which tool wrote it. These are the checks the tool didn't run for you.

Built by [@TheLLMArchitect](https://youtube.com/@TheLLMArchitect). Fork it, copy it, drop it in your repo. That's the point.

---

## The 10-minute pass (if you do nothing else)

Three questions. If you can't answer all three with "checked," you're not ready to ship.

- [ ] **Who can see what they shouldn't?** — access control
- [ ] **Where did my secrets end up?** — credentials
- [ ] **Did anyone actually review this?** — the review gate

The full list below is how you turn "not sure" into "checked."

---

## 1. Access control — start here, this is where AI fails hardest

Broken access control is the single most common flaw in AI-built apps. [Moltbook](#why-these-specific-items--the-receipts), [the Lovable CVE](#why-these-specific-items--the-receipts), and *every one* of the five agents [Tenzai tested](#why-these-specific-items--the-receipts) failed here. AI checks that you're *someone*. It forgets to check you're the *right* someone.

- [ ] Log in as User A. Try to read or edit User B's data by changing an ID in the URL or request body. It must fail.
- [ ] Every data fetch verifies **ownership**, not just authentication ("is this record theirs?" — not just "are they logged in?").
- [ ] Using Supabase / Firebase / any client-queried DB: **Row Level Security is enabled on every table**, and the policies actually restrict rows. Test them — don't just confirm a policy exists.
- [ ] Admin-only actions verify the user's role **server-side**, not by hiding a button in the UI.
- [ ] Removing the auth header or cookie from a request results in **denied**, not silent success as an anonymous user.
- [ ] Sensitive resources aren't reachable just by guessing sequential IDs — or ownership is enforced regardless of the ID.
- [ ] Storage buckets (Supabase Storage, Firebase Storage, S3) aren't publicly readable or writable unless that's the explicit intent — uploaded files get the same ownership checks as database rows.

## 2. Secrets & credentials

58% of tested AI-built apps ship a key or credential in reachable code. Moltbook shipped its database key to every visitor's browser and exposed 1.5M tokens.

- [ ] No API keys, DB passwords, or tokens in client-side code. Check the JS bundle, the network tab, and view-source.
- [ ] Secrets live in **server-side environment variables**, never committed to the repo.
- [ ] Scan the **full git history** for secrets, not just current files (`gitleaks`, `trufflehog`). Rotate anything you find — it's already public.
- [ ] `.env`, key files, and credentials are in `.gitignore` **before** the first commit.
- [ ] Any key that must reach the client (e.g. a public anon key) is scoped/restricted and is only safe to expose *because* server-side rules protect the data behind it.
- [ ] Third-party keys (OpenAI, Stripe, etc.) have spending limits or usage caps set.

## 3. Authentication & sessions

- [ ] Passwords are hashed with bcrypt/argon2 — never stored or logged in plaintext.
- [ ] Session tokens expire and can be invalidated. Logout actually ends the session.
- [ ] No default, test, or demo credentials left in the code or database.
- [ ] Password reset can't be used to take over another account — tokens are single-use, expiring, and tied to the user.
- [ ] Every auth check runs server-side. A user who bypasses the frontend still can't get in.

## 4. Input handling & injection

AI handles textbook SQL injection and XSS *okay* — and still ships them. Assume nothing is safe by default.

- [ ] Database queries use parameterized queries or an ORM — **never** string-concatenated user input.
- [ ] User-supplied content is escaped/sanitized before rendering (XSS).
- [ ] File uploads validate type and size and are never served or executed as arbitrary content.
- [ ] Any user input that reaches a shell, template, or `eval` is validated or removed.
- [ ] Server-side requests built from user input can't be pointed at internal services (SSRF) — a flaw class that showed up repeatedly in the Tenzai test.

## 5. Data exposure & configuration

- [ ] Debug mode is **off** in production. Error responses don't leak stack traces or internals.
- [ ] CORS is not set to `*` in production. (AI loves to do this to silence a dev error.)
- [ ] State-changing requests are protected against CSRF — via same-site cookies, CSRF tokens, or framework defaults you've verified are actually on. (Zero of the 15 Tenzai apps had any CSRF protection.)
- [ ] API responses return only the fields the client needs — no dumping full user records with hashes, internal flags, or other users' rows.
- [ ] Security headers are set: HTTPS enforced, HSTS, a sensible CSP. (Zero of 15 apps in the Tenzai test set any.)
- [ ] Rate limiting on login, signup, and any expensive or enumerable endpoint.
- [ ] Logs don't record secrets, tokens, or full PII.

## 6. Dependencies & supply chain

AI hallucinates package names and pulls in dependencies nobody reviewed.

- [ ] Every imported package actually exists and is the one you meant — watch for hallucinated or typosquatted names.
- [ ] `npm audit` / `pip-audit` / equivalent run clean of known-critical vulns.
- [ ] Lockfile committed; dependencies pinned.
- [ ] No pasted code making network calls you didn't ask for.

## 7. The review gate — the habit that prevents all of the above

- [ ] AI-generated code got reviewed the way you'd review a junior dev's PR — especially auth, access control, and input handling.
- [ ] You can explain what every security-relevant block does. If you can't, it doesn't ship.
- [ ] An automated scanner ran against the **deployed** app (most catch exposed secrets, obvious injection, and misconfig).
- [ ] Someone other than the author — or a deliberate second pass by you — looked at the security-critical paths.

---

## How to use this

- **Solo / prototype:** run the 10-minute pass every time; run the full list before any real user touches it.
- **Team:** paste this into your PR template or a pre-launch issue and require the boxes before "ship."
- **Managers:** this is your pre-launch gate. No security engineer required to ask these questions.

**One scope note:** this checklist covers the app AI built for you. If your app *itself* has LLM features — chat, agents, tool calls — that's a different attack surface (prompt injection, tool abuse, data exfiltration through the model) and a different checklist. That's covered in [the blueprint](https://youtube.com/@TheLLMArchitect).

## Why these specific items — the receipts

Every check here traces to a real, documented failure in AI-built software:

- **Moltbook** — 1.5M API tokens + 35K emails exposed days after launch; root cause was a database key in the browser with Row Level Security never enabled. [Wiz](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys)
- **Lovable (CVE-2025-48757)** — insufficient Row Level Security let unauthenticated attackers read/write arbitrary tables across 170+ apps. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-48757) · [Disclosure](https://mattpalmer.io/posts/2025/05/CVE-2025-48757/)
- **GuardMint Q1 2026** — 58% of tested vibe-coded apps exposed API keys or credentials. [Report](https://guardmint.io/articles/article-vibe-coding-security-risks.html)
- **Tenzai (Dec 2025)** — five AI coding agents, identical prompts; 69 vulnerabilities across 15 apps, every agent shipped vulnerable code, and all failed hardest at authorization. Zero apps set security headers or CSRF protection. [Study](https://blog.tenzai.com/bad-vibes-comparing-the-secure-coding-capabilities-of-popular-coding-agents/)

## What's next

This checklist tells you **what** to check. The blueprint shows you **how** — wiring these checks into your PR template and CI so they run on every ship, not just the launches you remember to be scared about. [Get the blueprint →](https://youtube.com/@TheLLMArchitect)

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use it, adapt it, share it. Keep the attribution.

Built by [@TheLLMArchitect](https://youtube.com/@TheLLMArchitect). If this saved you, the walkthrough video is where each check gets shown in action.
