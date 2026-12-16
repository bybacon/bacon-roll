---
layout: post
title: "Onboard Your Agent Like a New Hire"
date: 2026-12-16 20:00:00 +0100
author: Alex
description: "Nobody hands a new developer a one-line ticket on day one and walks away. We do exactly that to agents every morning. The instructions file is an onboarding document - write it like one."
tags: [ai, teams]
---

Picture a new developer's first day. No walk through the codebase. Nobody explains how the team works, how to run the tests, or which parts of the system are fragile. You hand them a ticket with one sentence on it and walk away.

An hour later you come back and you're annoyed. They used the wrong test framework. They put the file in the wrong place. They rebuilt something that already existed two directories over.

Nobody would do that to a person. If they did, nobody would blame the new hire.

We do it to agents every morning.

---

An agent is the strangest new hire you'll ever have. It knows every language, every framework, every library. It types faster than the whole team combined. And it knows nothing about you.

It doesn't know that you write the scenario before the code. It doesn't know that the billing module is held together with tape and should not be touched without asking. It doesn't know that you decided against that popular library two years ago, or why. It doesn't know what "done" means on this team.

A human hire picks these things up in the first weeks, slowly, by asking and by getting it wrong once. Then they keep them.

The agent doesn't keep anything. Tomorrow it starts again, on its first day, with the same blank look. It is a brilliant new hire with no memory, every single morning.

---

We already know how to solve this, because it's the same problem as onboarding people. You write it down.

Every agent tool has a place for it - an instructions file that gets read at the start of every session. Most teams treat that file like a config: a few lines someone added in a hurry after the agent did something stupid. "Don't use npm." "Always run the linter."

That's not onboarding. That's a list of old injuries.

An onboarding document answers the questions a new person would ask in their first week:

**How do I run this?** Setup, tests, the one command that tells you if you broke something.

**How do we work here?** The order of things. Scenario first, then the code. Small commits. What goes in a commit message.

**Where do things live?** The structure, the naming, and the place where a new thing of a given kind belongs.

**What should I stay away from?** The fragile parts, the generated files, the things that look wrong but are that way on purpose.

**Why?** This is the one that gets skipped, and it matters most. A rule without a reason gets followed literally, and applied in the wrong places. A rule with a reason gets applied with judgment. That's true for people and it's just as true for agents.

**When am I done?** Tests green is not done. Say what done is.

---

There's a simple test for whether your instructions file is any good: hand it to a human.

Would a new developer, reading only this file, be able to do a decent first ticket? If yes, the agent can too. If the file only makes sense to someone who already knows the project, you've written notes to yourself.

This also means one document does both jobs. A good onboarding document for the agent is a good onboarding document for the next person who joins. Most teams have neither. Writing one gets you both.

---

Onboarding is a loop. You don't write the document once and forget it.

When a junior developer makes a mistake, a good lead doesn't just fix the code. They ask what the junior didn't know, and make sure the next one knows it. The fix goes into the person, or into the team's way of working.

Do the same with the agent. When it gets something wrong, there are two things to fix: the output, and the reason it happened. If you only fix the output, you'll fix it again tomorrow. And the day after. The agent isn't learning from your corrections in the chat. The file is the only thing that learns.

One warning in the other direction: don't write a novel. Nobody reads the forty-page handbook, and an agent that has to wade through forty pages gives each line less weight. Keep what a new hire needs. Delete what's no longer true. An onboarding document full of outdated rules is worse than none, because it will be followed.

---

What it knows about your team tomorrow is what you wrote down today.

So write it down.
