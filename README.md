# Nastia Gritsay

**AI agents can build an app in weeks. I make it earn.**

I'm a product designer, 12 years in, and I design how products make money. At GoodNotes, an app with 25M+ users, I designed the marketplace that earned $1M in its first year. At MOBA Trainer I'm head of product and design, and I lead monetization. Soft paywalls lifted new-user conversion by 30 to 40%, a team result, and I designed Puzzle Rush, a campaign with Ubisoft where 16,517 of 52,964 visitors (75.5%) left their email, and we tested coaching prices by raising them every five buyers. Its iPhone app went from first commit to the App Store in 30 days, with 1,295 of its 1,613 commits written or co-written by Claude (by 15 Dec 2026). My own app, [Jingjok](https://jingjok.app), took 57 days, and every plan in it is priced against what its AI costs to serve.

Agents write code fast. They also write "unlimited" on a paywall, promise what the plan doesn't give, and ship a plan that costs more than it earns. This GitHub is the rules and tools I use so that doesn't happen.

Now designing at Eunice. Based on Koh Phangan, working remotely.

## Pick the one you need

| You want to | Start here |
| --- | --- |
| Make sure every price and plan promise matches the code, and no plan costs more than it earns | [rules-as-checks](https://github.com/angritsay/rules-as-checks) |
| Sell a course from a static site: lesson 1 free, the rest opens when the payment goes through | [course-gate-worker](https://github.com/angritsay/course-gate-worker) |
| Turn a recorded call into a PRD your agent builds from, and see what the next call changes | [meeting-to-prd](https://github.com/angritsay/meeting-to-prd) |
| Get an iPhone app through App Review and into every language, without CI minutes | [app-release-kit](https://github.com/angritsay/app-release-kit) |
| Use the Claude skills I run every week: growth strategy, a blunt critic, game feel, post cards | [nastia-stack](https://github.com/angritsay/nastia-stack) |

Every repo has a two-minute start, an `AGENTS.md` your agent follows, and a worked example you can read before you install anything.

## Watch one app go through all of it

Tidepool is a made-up iPhone app for open-water swimmers. The kits take it from the first call to a paywall that keeps its promises, and every file it produced is in the repos:

1. **First call → PRD.** A kickoff call becomes a [PRD](https://github.com/angritsay/meeting-to-prd/blob/main/examples/tidepool/prd.md). The second call moves the alert time and floats a paywall, and the [impact check](https://github.com/angritsay/meeting-to-prd/blob/main/examples/tidepool/impact.md) shows exactly what moves. The agent gets a [design brief](https://github.com/angritsay/meeting-to-prd/blob/main/examples/tidepool/design-brief.md) before it builds.
2. **Build → App Review.** A [risk report](https://github.com/angritsay/app-release-kit/blob/main/examples/tidepool/ship-ready-report.md) before submitting, [review notes](https://github.com/angritsay/app-release-kit/blob/main/examples/tidepool/review-notes.md) for Apple, store texts that pass a length checker, and a [release sweep](https://github.com/angritsay/app-release-kit/blob/main/examples/tidepool/release-sweep.md) of every page that still shows the old version.
3. **Launch → posts.** A [growth brief](https://github.com/angritsay/nastia-stack/blob/main/examples/tidepool/growth-brief.md), a [critic review](https://github.com/angritsay/nastia-stack/blob/main/examples/tidepool/critic-review.md) with a kill test, and post cards rendered from one brand file:

<img src="https://github.com/angritsay/nastia-stack/raw/main/examples/tidepool/cards/alerts-number.jpg" width="240" alt="A post card rendered by card-studio for the Tidepool example">

4. **Paywall → checks.** Before the price goes live, [rules-as-checks](https://github.com/angritsay/rules-as-checks/tree/main/examples/tidepool) catches "unlimited" and a typed-in price on the paywall, and a store text that still promises 100 alerts when the plan gives 120. It also works out that Plus costs at most $1.08 a month to serve.

## Three rules I don't break

1. **Every promise comes from one list.** The store, the pricing page and the paywall say the same thing, and a check fails when they don't.
2. **Price for the user who uses everything.** Each plan has a cost ceiling worked out from its worst case, not the average.
3. **Every number has a source.** If I can't point to it, it doesn't ship.

## Say hi

My work, case by case: **[nastiadesigns.com/work](https://nastiadesigns.com/work)**

[LinkedIn](https://www.linkedin.com/in/gritsay-design) · gritsay.design@gmail.com

🩵
