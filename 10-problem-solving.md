# Problem Solving: Deep Dive

This is the meta-skill underneath all the others. The image listed it last, but it's really the thing the entire list is in service of. Data structures, algorithms, system design, debugging: they're all tools, and problem solving is knowing which tool, when, and whether you're even solving the right problem in the first place. This deep dive is about the thinking process itself, which is the part that actually separates senior engineers from everyone else, because the syntax is the easy part and always was.

That's truer in 2026 than ever. AI tools have made the syntax nearly free. What they can't do for you is decide what problem is worth solving, notice that the ticket describes the wrong solution, or choose which tradeoff the business can live with. The faster code gets written, the more of the job is the thinking in this file.

## Understand the problem before you solve it

The most expensive mistakes in software are solutions to the wrong problem, built quickly and correctly. A flawless implementation of the wrong thing is pure waste, and it's depressingly common, because the urge to start coding is strong and understanding feels like delay.

Before writing anything, make sure you can state:

- **What success actually looks like.** What's the desired outcome, in concrete terms? If you can't describe done, you can't build it.
- **The real constraints.** Performance, scale, deadlines, team capabilities, existing systems you must work within. Constraints aren't obstacles; they're what shapes the solution, and pretending they don't exist just means discovering them painfully later.
- **What's explicitly out of scope.** Knowing what you're *not* building is as valuable as knowing what you are, because scope creep is where projects go to die.

On the job, this means **not trusting the ticket's framing.** The person who wrote it often already guessed at a solution and described that, rather than the actual underlying need. "Add a button that exports to CSV" might really mean "I need to get this data into my accounting tool," and the right solution might be a direct integration, not a button. Ask what they're trying to accomplish, not just what they asked for. The famous failure is building the faster horse when the person needed to get somewhere faster. In an interview, this same instinct shows up as asking clarifying questions before diving in, which is most of what distinguishes a strong candidate.

## Decompose: big problems are small problems wearing a trench coat

A problem that feels overwhelming is usually several manageable problems stacked together. The core move is breaking it into parts you can reason about independently, solving each, and composing them back.

The art is finding the **seams**: the natural fault lines where the problem splits into pieces that don't depend too heavily on each other. Good decomposition produces parts you can understand, build, and test in isolation. Bad decomposition produces parts so entangled that you have to hold all of them in your head at once, which defeats the purpose.

A useful signal: **if you can't break a problem down, you don't understand it well enough yet.** That inability is information. It means step back and study the problem more, rather than pushing forward and building something tangled. Often the act of trying to find clean seams teaches you what the problem actually is.

## Solve a simpler version first

When you're stuck on the full problem, deliberately strip it down. Solve it for one element instead of many. Solve it assuming the input is sorted. Solve it with infinite memory or no time limit. Solve the two-dimensional case before the n-dimensional one.

The simplified solution almost always teaches you something about the real one. Frequently the real solution turns out to be the simple solution plus a tweak, an insight you'd never have reached by staring at the full complexity head-on. This is how most hard algorithm problems actually get cracked, and it works just as well for system design (design for ten users, then ask what breaks at ten million) and for debugging (find the smallest input that still triggers the bug). Reducing a problem to its simplest form that still has the essential difficulty is a genuine senior skill.

## Reason about tradeoffs explicitly

There is rarely one right answer in real engineering, only options with different costs. Seniority is making the tradeoff visible and choosing deliberately, rather than picking out of habit. The recurring dimensions:

- **Time vs space.** Faster usually costs more memory, and vice versa.
- **Simplicity vs flexibility.** A general solution handles more cases but is harder to understand and maintain. Over-engineering for hypothetical future needs is as real a sin as under-engineering for obvious ones.
- **Build vs buy.** Writing it yourself gives control; using an existing tool saves time. Reinventing a database is rarely wise.
- **Speed of delivery vs robustness.** Sometimes a quick solution that ships now beats a perfect one next quarter. Sometimes the quick version is a trap that costs ten times more later. Telling these apart is judgment.
- **Consistency vs availability vs latency.** The distributed-systems trilemma that shows up whenever data lives in more than one place.

The skill is naming the tradeoff out loud. "I'm choosing the simpler design and accepting that it won't handle case X, because case X is unlikely and we can revisit it" is a senior sentence. Choosing without articulating the cost is how teams end up surprised by consequences they could have seen coming.

## Make it work, make it right, make it fast, in that order

This ordering, from Kent Beck, prevents a huge amount of wasted effort:

1. **Make it work.** Get a correct solution, even an ugly one. A working baseline is something you can ship if you run out of time, and something to measure improvements against. Don't polish what you haven't proven correct.
2. **Make it right.** Clean it up: clear names, sensible structure, handled edge cases, so the next person (often future you) can maintain it.
3. **Make it fast.** Optimize, but only if measurement says you need to, and only the part that measurement says is slow.

The cardinal error this prevents is **premature optimization**: pouring effort into making something fast that didn't need to be, often while the actual bottleneck sits untouched elsewhere. Most code doesn't need to be fast; it needs to be correct and clear. Profile before optimizing, always, because intuition about performance is reliably wrong. Correctness first also gives you a safety net: a working reference to check your faster version against.

## Know when to stop

Two opposite failure modes, and judgment is telling them apart:

- **Over-polishing.** Perfect is the enemy of shipped. Past a point, more refinement costs more than it's worth, and the good-enough solution that ships today beats the perfect one that ships next month. Recognizing the point of diminishing returns is a senior skill.
- **Under-building.** The flip side: "good enough" that's actually a trap, where cutting a corner now will cost ten times more to fix once it's load-bearing and entangled with everything else.

The same fork shows up in debugging (stop when the fix is solid, not when you've gold-plated it) and design (build for the scale you'll plausibly reach, not the scale you fantasize about). There's no formula. It's a judgment built from having been burned both ways, which is most of what experience actually buys you.

## Problem solving with AI in the loop

Working with an assistant or an agent doesn't skip any of the steps above. It moves where your effort goes.

- **The spec is the work now.** An assistant builds exactly what you describe, quickly and confidently, so a fuzzy problem statement turns into a lot of wrong code very fast. Writing down the goal, the constraints, what's out of scope, and how you'll know it's done is the most valuable thing you can hand it. It's the same "understand before you build" step, it just pays off faster.
- **Decompose for the tool.** Assistants do best on well bounded pieces with clear inputs and outputs. Finding the seams in a problem is how you get good results from them, the same way it's how you get good results from a team.
- **Prototype cheaply, then decide.** Trying three approaches used to cost a week. Now it can cost an afternoon. Use that to compare real options instead of arguing about hypothetical ones, then throw away the losers.
- **Keep the judgment.** The tool can list tradeoffs. Choosing between them, knowing when good enough is good enough, and owning the result are still your job.
- **Watch for skill fade.** If you hand off every hard problem, you stop getting better at hard problems. Solve some on your own on purpose, especially the ones you're weakest at.

## Communicate the thinking

Solving the problem in your head isn't enough; the solution has to survive contact with other people. The senior engineers who have outsized impact are usually the ones who can **explain their reasoning clearly**: why this approach, what was considered and rejected, what the tradeoffs are, what they're uncertain about. This is what makes design reviews productive, what lets others build on your work, and what turns a good individual solution into a good team decision. A brilliant solution nobody understands is a liability, because only you can maintain it and only you trust it. The same goes for a solution an assistant produced that nobody on the team, including you, can explain.

## The loop that ties it all together

Underneath every technique is a simple cycle: **understand, plan, do, reflect.**

- **Understand** the real problem and its constraints.
- **Plan** an approach: decompose, consider options, pick one with the tradeoffs named.
- **Do** it: make it work, then right, then fast.
- **Reflect** on what happened.

The **reflect** step is the one almost everyone skips, and it's the one that compounds. After solving something, spend a few minutes on what worked, what you'd do differently, and what you learned. That deliberate reflection is the entire difference between ten years of experience and one year of experience repeated ten times. Engineers who reflect get visibly sharper each year; engineers who don't plateau and then wonder why the junior who started reflecting passed them.

## The mindset

Problem solving is the durable skill, the one that transfers across every language, framework, and domain you'll ever work in, because it operates above all of them. Understand before you build. Decompose the overwhelming into the manageable. Simplify when stuck. Make tradeoffs deliberately and out loud. Get it working before getting it perfect. Know when to stop in both directions. Communicate your reasoning. And reflect, so each problem makes you better at the next one. Master this and the specific technologies become details, which is exactly why the original advice was to stop worrying about which language is best and focus on the thinking. The thinking is the job.
