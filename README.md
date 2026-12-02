# TikTok Online Assessment Questions: Real Examples From Recent Sessions, the New CodeSignal Format, and a Prep Plan That Fits the Clock (Batch Rules Most Guides Skip)

TikTok's online assessment is a timed coding screen sent within days of applying or getting a referral. For most SDE and new-grad roles it has meant 2–4 algorithm questions in a 60–120 minute window, auto-graded on hidden test cases, with a reputation for running harder than most companies' screens. That's the short answer. The longer answer matters more, because the format has actually changed: sessions in 2024 and 2025 ran on HackerRank with a mix of multiple-choice and coding, while candidates taking it in 2026 report four coding problems on CodeSignal, 70–90 minutes, camera on with screen sharing, and no multiple-choice at all.

This piece covers what recent sessions actually contained, the rules written into TikTok's own invite email (including what happens if you miss it), a full set of real questions from a 2025 session, and a prep plan built around how the test is graded.

> **Quick take:** most candidates fail TikTok's OA on pattern recognition speed or on inefficient solutions, not on missing knowledge. If you want a structured, pattern-first way to drill instead of grinding thousands of random LeetCode problems, AlgoMonster is the tool built for exactly that. Pro is listed around $99/year (or $189 lifetime at recent promotional pricing). 👉 [View AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## The format keeps shifting, so date your sources

One of the biggest traps when researching this test is that guides written 12 months ago describe a different exam. Here's what candidates have actually reported, by session:

| When | Platform / setup | Reported content |
| --- | --- | --- |
| Oct–Nov 2024 | HackerRank, 110 minutes once started | One candidate: 5 MCQs + 2 coding (both hashmap-based). An iOS candidate: CS-fundamentals MCQs (OS, linked lists, AVL trees) + 2 two-pointer problems, "surprisingly easy" |
| Aug 2025 | Timed OA | 3 multiple-choice questions + 2 hard coding problems |
| 2026 reports | CodeSignal, 70–90 min, camera on, screen shared | 4 coding problems, no MCQs, points weighted so the third and fourth problems decide the score |

TikTok runs these assessments in batches and rotates content by role, region, and batch, so treat every fixed claim ("it's always 3 MCQs and 2 coding questions") as one data point. The safest planning assumption: medium-to-hard algorithm questions, at least one genuinely difficult, with the possibility of a short CS-fundamentals MCQ section depending on the role.

## The rules in TikTok's invite email

A candidate posted the actual HackerRank invitation from a November 2024 batch, and several details in it rarely make it into the big guides:

- **The timer cannot be paused.** You get 110 minutes from the moment you start, within a multi-day completion window (theirs ran Nov 16–20, Pacific Time).
- **Your link is unique and expires.** Sharing it kills it, and an expired link can't be reopened.
- **Miss the OA and you get exactly one re-invite**, for the batch happening one week later. Miss that second invitation and TikTok will not invite you again. You also can't choose your batch.
- **The email states plainly:** "Taking this online assessment does not guarantee that you will move forward to the first interview."

That last line is worth internalizing before you invest two weeks of prep. On Reddit, a candidate who self-reported a perfect score (all test cases passing on both coding problems, maybe one MCQ wrong) was still rejected. Another candidate with a referral and a profile matching the job description exactly finished the OA and heard nothing back, attributing it to competition and international-student visa timing. Pass the OA and you're in the running. Plenty of people in the running still don't advance.

## Real questions from a recent session

A candidate report from August 2025 shared the complete question set. This is what "medium-to-hard with an MCQ twist" looks like in practice.

**Multiple-choice:**

1. **String construction cost.** You can append any character to a string for 5 points, or copy any suffix of the current string and append it for 5 points. What's the minimum cost to build "abhibhibhi"? (Options: 35 / 30 / 25 / 20.) You can verify this one yourself: four appends cost 20, then copy the suffix "bhi" (5) to get "abhibhi", then copy "bhi" again (5). That lands on 30, which is one of the options.
2. **Statistics bias.** The Brodie helmet scenario: after the helmet was introduced in WWI, field hospitals saw a dramatic rise in severe head-injury admissions. Which bias is this? (Sampling, confirmation, survivorship, or susceptibility.) This is the textbook survivorship bias example, since soldiers who would previously have died never showed up in hospital counts.
3. **Skewed distributions.** For a right-skewed distribution, which statements hold? Both "the mean is greater than the mode" and "the mean is greater than the median" are correct picks.

**Coding:**

1. **Balanced parentheses with an efficiency budget.** Given an initial parenthesis sequence S, a toolkit of parentheses, and efficiency ratings for each, add zero or more parentheses so the sequence becomes balanced while maximizing total efficiency.
2. **Minimum moves to sort.** N points, where point i has weight[i] and each operation moves it right by dist[i]. Find the minimum number of operations to order the points by weight. Sample: n = 4, weight = [3, 6, 5, 1], dist = [4, 3, 2, 1], expected output 5.

Notice the mix. One MCQ is a disguised greedy/string problem, one is pure statistics trivia, one is conceptual stats. The coding questions are wordy, custom-framed problems rather than one-line LeetCode prompts. As one candidate put it, they are "2 LeetCode medium type questions that you won't see in all the code question banks."

Other reported draws from different batches back this up: two hashmap problems, a KMP string-matching question, MCQs on data structure operation complexities ("study the advantages and disadvantages of things like binary trees, hash tables"). Two or three years ago, candidates reported graph problems; one iOS-batch candidate guessed the difficulty may have been dialed down since.

## What topics show up, and why correct-but-slow code fails

Across reports, the recurring topic list looks like this:

- Arrays and strings, hash maps and sets
- Two pointers and sliding window
- Binary search, greedy, stack/queue
- Graph BFS/DFS (shows up in harder draws)
- Dynamic programming (occasional, and often the genuinely hard one)

The grading mechanism is the part that trips people up. Everything is scored automatically on hidden test cases, including large ones. A solution that is logically correct but runs in O(n²) on a problem sized for O(n log n) will fail the big cases and earn you nothing. Efficiency is not a bonus; it's part of passing. This is why "I solved it, I just didn't optimize" doesn't survive contact with a TikTok OA.

One practice question that circulates from prior sessions makes the point well: count pairs (i, j) where arr[i] != arr[j] and i < j. Trivial at small n, a real optimization problem when the input is large.

## A prep plan that matches how the test grades

Prep advice for this test tends to converge on four points, and they're all driven by the grading mechanics above rather than by taste:

1. **Learn patterns, not problems.** Two pointers for subarray work, hash maps for frequency counting, sliding window for optimal subarrays, prefix sums for range queries. TikTok's questions are custom-framed, so memorized solutions transfer poorly; recognized patterns transfer well.
2. **Secure the mediums first.** The bulk of any session is medium difficulty. Target writing clean, edge-case-safe code for a medium in 15–20 minutes.
3. **Drill efficiency against large inputs.** If your solution is correct, immediately ask what it does at n = 10⁵ or 10⁶ before moving on.
4. **Rehearse the clock, not just the problems.** The most common way to fail a passable OA is sinking 80 minutes into question one. Practice scanning all questions first, banking the ones you're confident in, then returning to the hardest. Do several full timed, multi-question simulations with no autocomplete and no debugger. A reasonable readiness bar: scoring 90%+ on mock OAs.

If you're short on time, prioritize DP, graphs, and sliding window, plus efficiency practice.

This is where AlgoMonster fits naturally. Its whole premise is that interviews draw on a small set of repeatable patterns, so instead of a 4,000-problem grind, it teaches patterns through decision flowcharts, code templates, visualizers, and timed "speedrun" drills for fast recognition. If your gap is "I've done LeetCode but I'm slow at identifying the approach under a timer," that's the specific skill it trains.

**Plans (as listed on AlgoMonster's pricing page, verified via an October 2026 third-party review):**

| Plan | Price | Billing | What you get | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | — | Entry-level access; enough to try the flowchart-and-template format before paying | [Try the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | $99/yr | Annual | Full Pro: core patterns, company question banks, AI coding interviews, low-level design, foundation, LLM and agentic-workflow courses | [See Pro Yearly at $99](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | $189 one-time | One payment | Same Pro content, no renewals ever | [Check Pro Lifetime pricing](https://algo.monster/subscribe?fpr=li69) |

A few honest caveats before you click, because the billing setup is the weakest part of the product:

- **There is no monthly plan.** Paid access means committing to at least a year.
- **Prices move with sales.** The official pages have shown inconsistencies ($99 vs $119 for Pro Yearly on different pages), and earlier third-party writeups listed much higher figures before discounts. Treat any price as that day's price.
- **Refunds are not clearly documented.** When checked in October 2026, the Terms and Conditions page had no refund, cancellation, or renewal section. Forum users report that cancelling stops only the next billing period and doesn't refund a charge already taken. Some users did get refunds by emailing support, others got no reply.
- **If you buy Pro Yearly, set a calendar reminder before the renewal date.** Or pay once for Lifetime at $189 and sidestep the issue entirely.

## FAQ

**What happens if I miss my TikTok OA?**
You'll be re-invited once, to the batch one week later. If you miss that second invitation too, TikTok will not re-invite you. Batches are assigned; you can't pick one.

**Is grinding LeetCode enough?**
LeetCode mediums are the right difficulty target, but TikTok frames its questions in custom scenarios, so raw problem memorization transfers poorly. Pattern recognition plus timed multi-question practice is what closes the gap.

**What do the multiple-choice questions cover?**
In sessions that include them: Big-O of operations on common data structures, trade-offs between binary trees and hash tables, OS basics, linked lists, AVL trees, and occasional statistics questions like bias types and distribution properties.

**Is the OA proctored?**
In 2026 reports on CodeSignal, yes: camera on and screen shared. There's also a practical constraint worth knowing: CodeSignal limits proctored assessments, and candidates report you can only take two in a 30-day window with no way to share a TikTok score with other companies. One candidate who took two proctored TikTok OAs landed in a cool-down period and couldn't take other companies' CodeSignal tests. Don't burn attempts casually.

**Does passing guarantee an interview?**
No. TikTok's own invite email says so explicitly, and candidates with perfect scores have still been rejected. Treat the OA as a serious filter, and right-size your prep investment accordingly.

## Which route makes sense for you

If your DSA is already sharp and you've done a handful of timed mocks, you may not need to buy anything; drill time allocation and large-input efficiency and you're set. If you're earlier in the process, or you keep failing timed assessments because you can't pick the right approach fast, a pattern-first course is the highest-leverage fix, and AlgoMonster Pro Yearly at $99 covers it. If renewals and surprise charges bother you at all, the $189 Lifetime plan is the safer purchase.

Before ordering, do two things: check today's price on the official page (it moves with sales), and if you go yearly, put a renewal reminder in your calendar the day you subscribe. 👉 [Open AlgoMonster's subscribe page to check current pricing](https://algo.monster/subscribe?fpr=li69)
