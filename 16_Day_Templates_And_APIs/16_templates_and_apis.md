<div align="center">

[<< Day 15 — Pick a Familiar Stack](../15_Day_Pick_A_Stack/15_pick_a_stack.md) | [Day 17 — API Keys & Secrets Hygiene >>](../17_Day_Secrets_Hygiene/17_secrets_hygiene.md)

</div>

# ⚡ Day 16 — Starter Templates & Public APIs

⏱️ **Estimated time:** 40–50 minutes

You don't have to build everything from scratch — and you shouldn't. Today you'll learn to use **starter templates** to skip boilerplate and **public APIs** to add powerful features in minutes. These are the biggest time-multipliers at any hackathon.

## Part 1: Starter templates

> 📖 A **starter template** (or "boilerplate"/"starter kit") is a pre-built project skeleton you copy and customize, so you don't waste hours on setup.

### Why templates are fair game

At most hackathons, **using open-source templates and libraries is explicitly allowed** — what must be original is the *project you build* during the event, not the boilerplate underneath. (Always confirm in the rules; see Day 4.) Starting from a template that already has the basics wired up can save you the first several hours.

### Where to find them

- **GitHub** — search "[your stack] starter" or "[your stack] boilerplate." Look for repos with a clear README and a recent update date.
- **Official framework starters** — most frameworks ship a "create new project" command or quickstart that *is* a template.
- **"Awesome" lists** — community-curated GitHub lists (e.g., "awesome-[topic]") collect quality templates and tools.

### How to pick a good one

- ✅ Clear README with setup steps.
- ✅ Recently maintained (not abandoned years ago).
- ✅ A permissive license (MIT, Apache) so you're allowed to use it.
- ✅ Simple enough that you understand what it does. (A giant template you can't read is a liability.)

> ⚠️ Don't start from a template so complex you spend your time *understanding* it. Sometimes a blank page is faster. Pick the *smallest* template that gives you a head start.

## Part 2: Public APIs

> 📖 An **API (Application Programming Interface)** lets your app talk to someone else's service and use its data or features. A **public API** is one anyone can use (often free, sometimes with a key).

### Why APIs are a hackathon superpower

APIs let a small team add features that would take weeks to build alone: maps, weather, payments, AI/text generation, image recognition, sending emails or texts, currency rates, and more. You call the API; it does the hard part. This is how a two-person team demos something that *looks* like it took a company to build.

### Categories of useful public APIs

- **Data** — weather, maps/geolocation, finance, sports, news, public/government datasets.
- **AI** — text generation, translation, image generation, speech-to-text, vision.
- **Communication** — email, SMS, chat notifications.
- **Media** — images, video, music metadata.
- **Utility** — QR codes, PDFs, currency conversion.

### How to evaluate an API for a hackathon

- **Free tier?** You want one that's free to test during the event.
- **Quick signup?** Some keys take time to approve — set them up *before* the event.
- **Good docs + examples?** You'll be reading these at 2 a.m. Clear docs matter more than power.
- **Reliable?** Check it's not deprecated. Test one call before you depend on it.

> 🔐 APIs usually need an **API key** — a private password for your app. Tomorrow (Day 17) is entirely about keeping those keys safe. For now: *never paste a key into public code.*

## Build a "head start" kit before the event

Pros arrive with a toolbox ready:

- A **starter template** for their stack, already cloned and running.
- **1–2 public APIs** they know, with keys created and a sample call tested.
- **Bookmarked docs** for both.

This is literally the "hackathon starter kit" mindset — and it can save you 3–5 hours on the day.

## 🏆 Real hackathon example

A huge share of hackathon demos are, under the hood, *a familiar template + one well-chosen API.* A team might take a basic web starter, wire in a maps API and an AI text API, and demo an app that "recommends a walking route and describes each landmark" — something that looks deeply impressive but was assembled from existing pieces in a weekend. That's not cheating; it's exactly the skill hackathons reward: **integrating existing tools creatively and fast.** Knowing which APIs exist is often more valuable than knowing how to build them from scratch.

## ✍️ Exercises

### Level 1

1. Find **one starter template** for your chosen stack on GitHub. Note its name, license, and last-updated date.
2. Find **one public API** that could power a feature in your Day 14 project. Write down what it does.

### Level 2

1. Clone or set up your chosen template and confirm it **runs locally.**
2. Read your chosen API's **"getting started" docs** and find: how to get a key, and what a basic request looks like. Summarize in two lines.

### Level 3

1. **Make one real API call** (using the API's docs, a test console, or a tiny script) and get a response back. Celebrate — that's the core skill! 🎉
2. Assemble a **"head start kit"** note in your notebook: your template link, 1–2 API links, where to get each key, and a tested sample call. This becomes part of your event-day prep.

## 📚 Resources

- [GitHub — Search](https://github.com/search) — search "[stack] starter" or "[stack] boilerplate"; check the README and license.
- [GitHub Topics — Public APIs](https://github.com/public-apis/public-apis) — a massive, well-known community list of free public APIs by category.
- [Devpost — Project Gallery](https://devpost.com/software) — check projects' "Built With" tags to discover popular APIs in your area.
- `[placeholder]` — Add the docs link for the specific API you choose, plus its free-tier signup page.

---

🎉 **CONGRATULATIONS!** You finished Day 16. You can now skip boilerplate with templates and add big features with APIs — the two biggest speed boosts at a hackathon. Tomorrow: keeping those API keys safe so you don't get burned. See you on Day 17! 🚀

<div align="center">

[<< Day 15 — Pick a Familiar Stack](../15_Day_Pick_A_Stack/15_pick_a_stack.md) | [Day 17 — API Keys & Secrets Hygiene >>](../17_Day_Secrets_Hygiene/17_secrets_hygiene.md)

</div>
