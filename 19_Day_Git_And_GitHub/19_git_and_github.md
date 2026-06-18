<div align="center">

[<< Day 18 — Using AI Coding Tools](../18_Day_AI_Coding_Tools/18_ai_coding_tools.md) | [Day 20 — Design & UX Shortcuts >>](../20_Day_Design_And_UX/20_design_and_ux.md)

</div>

# ⚡ Day 19 — Git & GitHub Basics

⏱️ **Estimated time:** 50–70 minutes (hands-on)

This is the **one concrete tool** this challenge requires everyone to learn — because *every* hackathon expects your code on GitHub. Today you'll learn just enough **git** to save your work, collaborate with a team, and submit confidently. No prior experience needed.

## Git vs. GitHub (they're different!)

- **Git** — a tool on your computer that tracks changes to your files over time (version control). It runs in the terminal.
- **GitHub** — a website that hosts your git projects online so you can back them up, share them, and collaborate.

> 🧠 Analogy: **git** is the "save game" system; **GitHub** is the cloud where your saves live and your team can access them.

## Why you can't skip this

- **Submission requires it.** Most hackathons ask for a public GitHub repo link.
- **Teamwork needs it.** Git lets multiple people edit the same project without overwriting each other.
- **It's a safety net.** Made a mess? Git lets you go back to a working version. (Lifesaver at hour 20.)

## Setup (do once)

1. **Install git.** Download from [git-scm.com](https://git-scm.com/downloads). Verify in a terminal:
   ```bash
   git --version
   ```
2. **Tell git who you are** (matches your GitHub identity):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. You already created a **GitHub account** on Day 6. ✅

## The core workflow (the 90% you'll use)

Here is the loop you'll repeat all weekend. Learn these seven commands and you're hackathon-ready.

```bash
# 1. Start tracking a project (run inside your project folder, once)
git init

# 2. See what's changed
git status

# 3. Stage the files you want to save (a dot = everything)
git add .

# 4. Save a snapshot with a message
git commit -m "Add deadline list to dashboard"

# 5. Connect your local repo to a GitHub repo (once; copy the URL from GitHub)
git remote add origin https://github.com/your-username/your-repo.git

# 6. Push your commits up to GitHub
git push -u origin main      # first push
git push                     # every push after that

# 7. Get teammates' changes down to your machine
git pull
```

That's the whole core loop: **add → commit → push**, and **pull** to get others' work. Repeat often.

> 💡 **Create the GitHub repo first** (the green "New" button on GitHub), then copy its URL into step 5. Or use the website "upload files" button if the terminal feels scary today — but learning these commands pays off fast.

## Commit early, commit often

The golden habit: **commit small, working changes frequently** with clear messages. Benefits:

- If something breaks, you can return to the last good commit.
- Your teammates see steady progress.
- Your commit history tells the story of your build (judges sometimes glance at it).

Good messages are short and describe *what changed*: `"Add login screen"`, `"Fix timeline sorting bug"`, `"Hardcode sample user for demo"`.

## Working as a team (the simple version)

For a weekend hackathon, keep collaboration simple:

- **Everyone clones the same repo:** `git clone <url>`
- **`git pull` before you start** working, to get the latest.
- **Commit and push small changes often** so others get them.
- **Coordinate who touches which files** to avoid clashing on the same lines.

> ⚠️ **Merge conflict?** It happens when two people edit the same lines. Don't panic — git marks the conflicting sections with `<<<<<<<`, `=======`, `>>>>>>>`. Pick the correct version, delete the markers, then commit. For a beginner team, *dividing files between people* prevents most conflicts.

## Don't forget Day 17!

Before your first `git add .`, make sure your `.gitignore` excludes `.env` and other secrets. **Check `git status` and confirm `.env` is *not* listed.** Committing secrets is the mistake to avoid — and now you have the commands to verify you didn't.

## 🏆 Real hackathon example

A classic 3 a.m. hackathon save: a team's code suddenly stops working after a risky change, and the demo is in six hours. Because they'd been *committing often*, they simply checked out their last working commit and were back in business in two minutes — crisis averted. Teams that *don't* use git (or commit once at the end) have no safety net; one bad change can wipe out hours of work with no way back. Git isn't bureaucracy — it's the seatbelt that lets you build fast without fear.

## ✍️ Exercises

### Level 1

1. **Install git** and run `git config` to set your name and email. Verify with `git --version`.
2. Create a new folder, run `git init`, add a file, and make your **first commit** with a clear message.

### Level 2

1. Create a **new repo on GitHub**, connect it with `git remote add origin ...`, and **push** your local commit up. Confirm it appears on GitHub.
2. Make a change, then run the full loop: `git status` → `git add .` → `git commit -m "..."` → `git push`. Do this twice with meaningful messages.

### Level 3

1. Add a `.gitignore` with `.env` in it, create a `.env` file, and confirm via `git status` that `.env` is **not** going to be committed. (Connects to Day 17!)
2. **Practice teamwork:** clone your repo into a second folder (simulating a teammate), make a commit there, push it, then `git pull` in the original folder to receive it.
3. Write yourself a **"git cheat sheet"** in your notebook with the 7 core commands so you never have to remember them under pressure.

## 📚 Resources

- [git-scm.com — Downloads](https://git-scm.com/downloads) — install git for your OS.
- [GitHub Docs — Git basics & Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world) — official beginner walkthrough.
- [GitHub Docs — Git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf) — a printable one-page reference (great for event day).
- [GitHub Skills](https://skills.github.com) — free, interactive courses that teach git/GitHub by doing.
- `[placeholder]` — Add a favorite beginner git tutorial (video or article) that made it click for you.

---

🎉 **CONGRATULATIONS!** You finished Day 19 — and you now command the one tool every hackathon requires. Saving, sharing, and submitting your code is no longer mysterious. Tomorrow we make your project *look* good with design and UX shortcuts. See you on Day 20! 🚀

<div align="center">

[<< Day 18 — Using AI Coding Tools](../18_Day_AI_Coding_Tools/18_ai_coding_tools.md) | [Day 20 — Design & UX Shortcuts >>](../20_Day_Design_And_UX/20_design_and_ux.md)

</div>
