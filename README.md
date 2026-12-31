<img src="assets/hero.svg" width="100%" alt="Lee K, software engineer. A crowd of dots, each standing for ten daily readers. A new version reaches 20% of them, then 50%, then everyone.">

Hi, I'm Lee 👋 I like building things I use myself. Here's what keeps me busy these days.

### 📚 Novel reader apps

Two Android apps for reading web novels and your own EPUB files, built with Flutter. We're a team of two, and I run most of the day-to-day work.

**📈 Key highlights (December 2026)**

New readers come in waves: they peak in early summer and thin out in autumn. This year the quiet spell ran longer than usual, and December broke it.

- 💰 **Best month so far for in-app purchases:** up about 70% from November, in a month that usually dips
- 👀 **Store page visits up 29%** with no paid ads, after a five-month slide
- 🛠️ **29% fewer readers hit a crash**
- ⏱️ **About 2 hours of reading a day** per active reader
- 🌍 **About 5,700 daily readers** across both apps

<details>
<summary>Where these numbers come from</summary>

The first four are for one app, compared with November 2026.

- **In-app purchases:** Google Play sales reports, Nov 2–30 vs Dec 1–28, without test purchases. Includes subscriptions and one-time purchases. "Best month" and "usually dips" compare every month since 2022.
- **Store page visits:** Google Play Console, people who could install the app, Nov 30–Dec 27 vs the 28 days before. The slide: Google Play store reports, June–November 2026.
- **Seasons:** Google Analytics, new readers by month since 2023, without those from ads.
- **Crashes:** Google Play, share of daily users who saw a crash: 0.36% to 0.26%.
- **Time and daily readers:** Google Analytics, December 2026.

</details>

### 🤖 Software development bots

I set up a small automated team to help run these apps: seven AI agents and one operations hub, all on a Mac mini. Two agents write code. The others check releases, answer reviews, track results, plan the work and keep everyone in sync.

- 🛰️ **One hub, app-ops:** checks every new version around the clock and pauses the release by itself if crashes jump. If a bot's run fails, it tries again and tells me.
- 📏 **One rulebook:** I change a rule once, and every bot works from the new version.
- 🧠 **Shared context:** one book of facts for all bots, each with an owner and a source. A weekly check flags the ones that have gone stale.
- 🧹 **Clean data by default:** daily numbers from Google Play and Analytics land in one format, with test purchases filtered out. A day only counts once its numbers have settled.

The routine stuff runs without me. I make the big calls, like releases and prices.

My favorite lesson so far: every bot used to keep its own copy of my rules. One day I cut the limit on heavy jobs from four to one, and one bot's notes still said four. 😅 The bot wasn't broken, its copy was just old. Now each rule and fact lives in one place, and the bots look it up.

### 🇻🇳 vn-ews

An early-warning app for the Vietnamese stock market. It keeps an eye on interest rates, exchange rates, credit growth and policy news, and pings my phone when something changes. It's built with Angular and runs on a Mac mini at home. I made it for myself, so please don't take it as investment advice.

### 🧩 At work

I build a shared UI component library that helps our web apps look and feel the same. The code belongs to my employer, so I can't show it here.

---

Most of my own code is private. If something here sounds interesting, say hi and I'll show you around. 🙂
