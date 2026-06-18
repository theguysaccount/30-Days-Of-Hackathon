<div align="center">

[<< Day 16 — Starter Templates & Public APIs](../16_Day_Templates_And_APIs/16_templates_and_apis.md) | [Day 18 — Using AI Coding Tools >>](../18_Day_AI_Coding_Tools/18_ai_coding_tools.md)

</div>

# ⚡ Day 17 — API Keys & Secrets Hygiene

⏱️ **Estimated time:** 35–45 minutes

Yesterday you learned APIs need a **key**. Today you learn to keep that key safe. This is a short but *critical* lesson: leaking a secret can mean a surprise bill, a disabled account, or a disqualification. The good news — the rules are simple, and once you know them, they're easy.

## What counts as a "secret"?

> 📖 A **secret** is any private credential that proves *you* are allowed to use a service: API keys, access tokens, passwords, and database connection strings.

If posting it publicly would let a stranger use a service *as you* (and possibly run up charges), it's a secret. Treat it like your house key — never leave it taped to the front door.

## The #1 rule: never commit secrets to your repo

The most common beginner mistake is hardcoding a key directly in the code and pushing it to a **public GitHub repo.** Bots actively scan public repos for keys within *seconds* of a push. The result can be a stolen key, abuse on your account, and a real bill.

> 🚫 **Don't do this:**
> ```js
> const apiKey = "sk-live-7f3a9b2c8e1d4f6a0b5c9d2e"; // ❌ now public forever
> ```

## The right way: environment variables + a `.env` file

The standard pattern, in almost every stack:

1. **Put secrets in a `.env` file** (a plain text file of `KEY=value` lines):
   ```text
   WEATHER_API_KEY=your_key_here
   AI_API_KEY=your_other_key_here
   ```
2. **Read them from the environment** in your code instead of pasting the value:
   ```js
   const apiKey = process.env.WEATHER_API_KEY; // ✅ value lives outside the code
   ```
   *(Each language has its own way to read environment variables — the idea is identical everywhere.)*
3. **Never commit the `.env` file.** Add it to `.gitignore`:
   ```text
   .env
   ```
   *(This very repo's `.gitignore` already ignores `.env` — a good habit baked in.)*
4. **Commit a `.env.example` instead** — same keys, no values — so teammates know what to fill in:
   ```text
   WEATHER_API_KEY=
   AI_API_KEY=
   ```

## More secret-safety habits

- **Front-end caution:** code that runs in the browser can't truly hide a key — anyone can view it. For sensitive/billable APIs, call them from a small backend, or use keys that are *meant* to be public (read the API docs). For a hackathon demo with a free-tier key, the risk is lower, but know the difference.
- **Use restricted keys** when the service offers them (limit scope, set spending caps, restrict by domain/IP).
- **Rotate (regenerate) a key immediately** if it's ever exposed — assume a leaked key is compromised.
- **Share secrets with teammates privately** (a password manager or DM), never in a public channel or committed file.
- **Delete or disable keys after the event** if you won't reuse them.

## If you accidentally commit a secret

Don't panic, act fast:

1. **Regenerate the key immediately** in the service's dashboard — the exposed one is now untrusted.
2. **Remove it from the code** and switch to the `.env` pattern.
3. Know that **deleting it from the latest commit isn't enough** — it remains in git history. The only reliable fix is to *rotate the key* (step 1). Cleaning git history is possible but advanced; rotating the key is what actually protects you.

> 💡 This is *exactly* why rule #1 exists: prevention is a thousand times easier than cleanup.

## 🏆 Real hackathon example

It's a rite of passage you want to *avoid*: a team pushes their project to a public repo to submit it, not realizing a cloud or AI API key is sitting in the code. Within minutes, automated scanners find it; sometimes the key gets abused before the demo even starts, and the team scrambles mid-event. Seasoned participants set up the `.env` + `.gitignore` pattern *before* writing any code, so a secret can never sneak into a commit. Five minutes of setup on day one prevents the single most common — and most painful — hackathon security mistake.

## ✍️ Exercises

### Level 1

1. In your own words, write down what a "secret" is and the #1 rule about committing them.
2. Create a `.env` file and a matching `.env.example` for an imaginary project with two keys.

### Level 2

1. Add `.env` to a `.gitignore` file. Confirm you understand *why* `.env.example` is committed but `.env` is not.
2. Take the bad hardcoded-key example above and rewrite it to read from an environment variable instead.

### Level 3

1. For the API you chose on Day 16, find out: does it offer **restricted keys** or **spending limits**? Write down how you'd lock it down.
2. Write a short **"secrets checklist"** for your event-day kit: `.env` created, `.gitignore` set, `.env.example` committed, keys shared privately, plan to rotate if leaked.
3. Research (don't do it on a real repo) what `git status` would show if `.env` is correctly ignored — you should *not* see `.env` listed. You'll verify this for real on Day 19.

## 📚 Resources

- [GitHub Docs — Keeping secrets out of your repository / push protection](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning) — how GitHub helps detect leaked secrets.
- [GitHub Docs — Ignoring files (.gitignore)](https://docs.github.com/en/get-started/getting-started-with-git/ignoring-files) — official guide to ignoring files like `.env`.
- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — reputable, deeper reference on handling secrets safely.
- `[placeholder]` — Add your chosen API's docs page describing key types and any spending/usage limits.

---

🎉 **CONGRATULATIONS!** You finished Day 17. You now handle API keys like a pro — and you've sidestepped the most common hackathon security mistake. Tomorrow: using AI coding tools to move fast *and* stay honest. See you on Day 18! 🚀

<div align="center">

[<< Day 16 — Starter Templates & Public APIs](../16_Day_Templates_And_APIs/16_templates_and_apis.md) | [Day 18 — Using AI Coding Tools >>](../18_Day_AI_Coding_Tools/18_ai_coding_tools.md)

</div>
