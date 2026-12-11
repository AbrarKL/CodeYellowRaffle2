# CodeYellow Raffle (v2)

> **Status: retired in 2020.** The retailers it supported have changed their sites since, so this code no longer runs. It's kept as a record of a product I built and ran. Version 1 is [here](https://github.com/AbrarKL/CodeYellowRaffle).

CodeYellow was a Windows desktop app that automated entries into online sneaker raffles on 51 retailer sites. I built it with one other developer in 2019–2020, when I was 17–18, and ran it as a paid product with more than 2,250 paying customers in 40 countries.

![The codeyellow.io homepage, as captured by the Wayback Machine in August 2020](docs/homepage.png)

## At a glance

| | |
| --- | --- |
| **Built** | March 2019 to March 2020. Work started about a month before the Git history, which begins on 14 April 2019 with that first skeleton: login, interface, captcha window and three test sites |
| **Team** | Two developers: me on the backend (178 commits) and my co-founder on the interface (88 commits) |
| **Customers** | 2,253 paying customers with cards from 40 countries. By December 2019, 1,506 people held lifetime licences and 427 were paying monthly |
| **Sales** | 2,944 payments, with no refunds (April 2019 to November 2020) |
| **Sites supported** | 51 site modules in v2, up from 42 in v1 |
| **Releases** | 28 versions shipped from October 2019 to March 2020 (0.0.2 to 0.4.5), roughly one every five or six days |
| **Stack** | Electron and Node.js desktop app, jQuery and Materialize UI, PHP API on codeyellow.io (not in this repo) |
| **Size** | About 40,000 lines of JavaScript |

## What this was, and how I see it now

CodeYellow was a raffle bot. Sneaker shops ran online raffles for limited releases, and CodeYellow automated entering them, so our users could submit far more entries than anyone entering by hand. They won a lot, and those wins are what made us popular.

We could have sold far more copies than we did. Instead we kept it exclusive and out of stock most of the time, because a raffle bot only works while few people have it. If everyone owns the same bot, nobody's odds improve and customers end up competing with each other.

Raffles were meant to give each person one fair chance, and bots like ours broke the shops' rules to get around that. At the time I was focused on the engineering problem. Today I'd rather put the same skills into work I can stand behind, like my final-year project on real-time game streaming.

## How it worked

```mermaid
flowchart LR
    UI["Desktop UI<br/>(jQuery + Materialize)"] -- "IPC" --> Core["Electron main process<br/>(task engine)"]
    Core --> Sites["51 site modules"]
    Sites -- "rotating proxies" --> Retail[("Retailer raffle forms")]
    Core --> Harvester["Captcha harvester window"]
    Core --> Solvers["Captcha solving services<br/>(Anti-Captcha, 2Captcha)"]
    Core -- "licence, entries, updates" --> API["codeyellow.io PHP API"]
    Core --> Discord["User's Discord webhook"]
```

- **Desktop app.** An Electron app whose UI talked to the main process over more than 20 IPC channels: starting and stopping tasks, saving profiles, proxies and settings, and testing proxies.
- **Task engine and site modules.** Each retailer had its own module. Every module started from the same entry point and followed roughly the same pattern: load the raffle, read its details, then submit the entry. Tasks ran one at a time or in bulk, rotated through the user's proxies, retried after a configurable delay, and streamed live status back to the UI.
- **Captchas.** 28 of the 51 modules needed a reCAPTCHA token. Users could solve them in a built-in harvester window that queued requests from all running tasks, or pay a solving service through its API.
- **Licensing.** Keys were bound to a machine's hardware ID and checked against our API at every launch. Users could deactivate a key to move it to a new PC.
- **Updates and distribution.** At startup the app checked a version endpoint and pointed users to the new build. Windows installers were built with electron-packager and electron-winstaller (Squirrel).
- **Other features.** A proxy tester that reported time to first byte, profile import and export, Discord notifications for each entry, and a feed of upcoming releases.
- **Server.** A PHP API on codeyellow.io handled sign-up, licence checks, entry history and release data. It isn't in this repo.

## From v1 to v2

| | v1 (April–October 2019, 138 commits) | v2 (July 2019–March 2020, 128 commits) |
| --- | --- | --- |
| **Sites** | 42 modules | 51 modules: 12 new retailers added, 3 regional JD Sports sites dropped |
| **Entering** | One click per raffle, with filters | Bulk task creation across profiles, three entry modes (delayed, idle and "human") and sting mode |
| **Access** | Account login | Licence keys tied to hardware ID, with activate and deactivate |
| **Captchas** | Built-in harvester only | Harvester plus Anti-Captcha and 2Captcha support |
| **API** | Original endpoints | New versioned API (`/api/v2`) |
| **Pricing** | Lifetime licences, plus a $3–$5 monthly plan until June 2019 | Subscription with a sign-up fee and a monthly renewal |

The rewrite went hand in hand with a change of business model. Lifetime sales closed on 6 September 2019, and v2 relaunched on 2 November 2019 as a subscription tied to licence keys. Version 2 was a major overhaul and a design upgrade. My co-founder rebuilt the interface, and I rebuilt how entries were made: bulk task creation across many profiles, entry modes that paced submissions, Instagram usernames for raffles that asked for one, and sting mode, which set up a whole batch of entries for one featured release from a single screen. The feature work was finished by mid-September 2019.

## The hard part: keeping 51 integrations working

Every module depended on one retailer's page structure, form fields and anti-bot setup, and any of them could change the night before a big release. That's a big reason there were 28 releases in five months.

- **How we found out:** customers usually told us first, in Discord, and we also watched the sites ourselves, by hand.
- **How fast we fixed it:** as soon as someone reported a problem, I'd get to my computer and start on a fix. Raffles stayed open for one to two weeks, so every hour a module was broken was an hour of entries users couldn't make.
- **What I learned:** finding out from customers means finding out last. An automated check that loads each site's form and compares its fields would have caught most changes first. More in [this write-up](https://abrarlone.dev/brittle-code.html).

## Running it as a product

- **Customers:** 2,253 paying customers. The biggest markets by card country were the US, UK, Japan and China.
- **Pricing:** v1 sold lifetime licences for $30 to $75, with the top price reaching $75 in late July 2019 as demand grew. 1,506 were sold, bringing in 72% of all revenue. From April to June 2019, v1 also sold a $3–$5 monthly plan. v2 charged a $30–$50 sign-up fee, then $15 or $25 a month.
- **Support:** setup guides on codeyellow.io, plus a Discord support channel. At first my co-founder and I answered everything; as we grew, we hired keen users to help, and I stayed in the channel throughout.
- **How it ended:** we stopped selling new copies in January 2020 (only two new subscribers after December 2019, both that month), and existing users could keep renewing. After the last release in March 2020 we built no new integrations, and a small group renewed until the last payment in November. Two things ended it: the market was saturated with raffle bots and shops filtered entries much harder, checking email addresses and other details so that real people would win; and burnout, because as the only backend developer every site change, new integration and new bot-detection system landed on me. We shut it down at the end of 2020.

## Evidence

- **Code:** the full commit history in this repo and [v1](https://github.com/AbrarKL/CodeYellowRaffle), dated April 2019 to March 2020. All of it was written by hand, before AI coding assistants like Copilot and ChatGPT existed.
- **Payments:** the figures above come from our Stripe payment records. I'm happy to show them privately. They contain customer details, so they won't be published.
- **Website:** an [archived copy of codeyellow.io](https://web.archive.org/web/20200804055419/https://codeyellow.io/) on the Wayback Machine, captured on 4 August 2020, plus the homepage screenshot at the top.

## What I'd do differently

1. **Share code instead of copying it.** All 51 modules carry their own copy of the proxy helpers, and starting a task runs through a 50-branch `if/else`. I'd build one shared HTTP, proxy and retry layer, and look up modules from a registry.
2. **Treat user data properly.** Profiles, including card details, were saved as plain JSON on the user's own PC, and the startup logging copied them into a local text log. Entries also sent our server more of the user's details than it needed. I'd encrypt local data with the operating system's keychain, never log secrets, and send the server only what it needs.
3. **Don't trust the client.** The request-signing secrets shipped inside the app, so anyone could extract them. Checks that matter belong on the server, with short-lived tokens.
4. **Detect breakage before users do.** There were no automated tests. I'd add a nightly check for each site that loads the form and raises an alert when its fields change.
5. **Keep dependencies current.** It was built on Electron 1.8 and the `request` library, which was deprecated in 2020.

## Credits

Built with my co-founder, who designed and built the interface: the app's screens, styling and layout. I built the backend, including the task engine and all 51 site integrations.
