---
layout: post
title: "The Slop Isn't Coming From the AI"
date: 2026-12-02 20:00:00 +0100
author: Alex
description: "Everyone complains about AI slop, and everyone blames the AI. But the agent builds what it's told, by whoever is telling it. Slop comes from inexperience, lazy specifications, and not caring how things are built."
tags: [ai, teams]
---

There's a lot of talk about AI slop. Code nobody can read. Pull requests nobody reviewed. Apps that look finished and fall over the first time someone uses them differently than the demo did. Everyone uses the word now, and everyone blames the AI.

I think the blame is in the wrong place. Slop comes from the people holding the AI.

---

Bad software is older than agents. What changed is who can produce it, and how much.

Incompetence used to limit itself. If you didn't know how to build a thing, the thing didn't get built. You got stuck on the first error, gave up, or went and found someone who knew. The skill it took to make something was roughly the skill it took to judge it.

That link is gone. An agent will build something far beyond what the person asking can understand, and it will run. So the person has an advanced thing on their screen and no way to tell whether it's any good. They can't review it, because they don't know what right looks like or what should be there.

That's the first source of slop: inexperienced people creating advanced things. That kind of work used to stay unfinished. Now it ships.

---

The second source is laziness.

Writing down what you want is work, the kind where you have to decide things. What happens when the input is empty. Who is allowed to do this. What "done" means. It was always the hard part of the job, and it's the part people are most eager to skip now that everything after it is nearly free.

So they type one sentence and hit enter. The agent fills every gap they left with a guess. Some guesses are good. Some aren't. The person can't tell which is which, because they never decided what they wanted in the first place. And then they're surprised by what came back.

I said it in [Vibes Don't Maintain](https://roll.bybacon.com/2026/10/14/vibes-dont-maintain.html) and it hasn't changed since: shit in, shit out. Don't expect wonders without effort.

---

The third source is the one that worries me most, because people say it out loud and they say it with pride.

I've heard people say: "I don't care about the programming language being used."

I've heard people say: "The agent will figure it out."

Both sentences sound modern, and both mean the same thing: I have decided not to know how my own product is built.

The language decides what you can host, what you can hire for, which libraries exist, how the thing fails. Not caring about it doesn't make the decision go away. It hands the decision to whatever the agent happened to reach for first.

And "the agent will figure it out" is true, which is the problem. It will figure *something* out. It always does. It will pick a structure, a database, a way to handle errors, and it will not stop to ask whether that's what you wanted, because you made it clear you didn't want to be asked.

If you don't care how it's built, nobody does. The agent certainly doesn't.

---

None of this is new. It's a leadership problem.

Working with agents is like leading a team. People have to be guided, motivated and controlled.

Guided: they need to know where this is going and what the constraints are. Motivated: they need to know why, because someone who knows the reason makes better calls in all the places you didn't spell out. Controlled: someone looks at the work, compares it against what was asked, and sends it back when it's wrong.

Take a team of good developers and cut all three strings. No direction, no reason, no review, just "build me something and tell me when it's done." Weird things will happen. They'll each build what they think you meant, in the way they find most interesting, and none of it will fit together. Nobody would look at that mess and say the developers are slop. They'd say the team had no lead.

It's the same with an agent, only faster. It does a week of unguided work in an afternoon, so the weird things arrive sooner and in larger quantities.

---

If the slop came from the AI, there would be nothing to do but wait for a better model. But it comes from people who lack the experience, skip the specification, and don't care how it's built. All three were the job before, and they still are.

The same agent that produces slop for one person produces solid work for another. Same model, same afternoon. The difference is who's holding the strings.
