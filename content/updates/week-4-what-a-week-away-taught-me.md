---
title: "What a week away taught me about running AI agents"
week: 4
date: "2026-11-30"
summary: "Travel is the best audit an agent setup can get. A week away showed me which jobs still quietly depended on me, why watchers should check outcomes rather than activity, and why read-only boundaries make agents more useful, not less."
draft: false
---

You find out what your agent setup really does when you stop looking at it. I spent most of this week travelling, in the air or asleep in another time zone, and the agents kept running. One important message still slipped through. The agents hadn't failed, exactly. I'd built a system that looked busy but still relied on me to notice when something went wrong.

A quick note on direction first. The local-model team this site used to describe is retired, so this log now covers how I actually use AI day to day. This week was its first real test.

## 1. Being away shows you which jobs still depend on you

At my desk, I'm the safety net without realising it. I glance at messages between tasks, I notice when an upload looks slow, and I close the sign-in window a scheduled job is waiting on. None of that is written down anywhere, so none of it is delegated.

Travel removes the safety net. This week a client message arrived while I was on a plane, a scheduled reporting job sat blocked behind a sign-in prompt, and the agent that should have caught the message only checked during my waking hours. Together they showed how much of "the system" was really me.

If you want to know what your setup depends on, don't ask what the agents do. Ask what you'd stop noticing if you disappeared for a week.

## 2. Watch outcomes, not activity

The client message was about files they couldn't see. My computer showed them as synced. In fact the upload had stalled and never finished, and by the time I saw the message they'd gone ahead with an earlier version. Nobody was upset, but it's exactly the miss this setup exists to prevent.

Every check in that chain was looking at activity: the file was "sent", the agent had "checked messages". None of them confirmed the outcome. Now, after a delivery, an agent verifies the files actually arrived within 30 minutes, rather than trusting what my computer says. The message watcher runs every hour around the clock and reads replies inside threads.

The same applies to email. A new watcher looks for messages I sent that never got an answer. One had sat unanswered for nine days before I noticed. "Sent" isn't the outcome. "Answered" is.

## 3. Context beats helpfulness

One automated check-in offered to help me book travel to the country I was flying into that day. It hadn't looked at my calendar. Harmless, but a helpful message without context is just noise, and noise trains you to ignore what matters.

So I've made my morning briefing stricter rather than longer. Overdue client work goes to the top, including deadlines I promised in an email or chat that never made it onto my project board. If an agent can't say why something matters today, it shouldn't be in front of me.

## 4. Boundaries make agents more useful, not less

This week I added a finance agent. It organises records, tracks due dates and prepares material for tax time. It's read-only on money: it can't pay, file or send anything without my approval. On its first run it backed up my records before filling in a few missing entries, which is exactly the instinct I want.

Linking my bank directly didn't work, because the connector doesn't support Australian banks. Rather than open a new account to suit the tool, I went with monthly exports.

The same principle applies to checking work. A separate, read-only agent reviewed the full purchase journey on a client's live site and logged each problem with steps to reproduce it, without changing anything. Work should be checked by something other than the agent that did it, and the checker shouldn't be able to "fix" what it finds.

## 5. Make watching cheap enough to leave on

An hourly watcher that runs an AI model every time adds up quickly. Most of mine now run as simple saved scripts that only wake a model when something new turns up. That keeps round-the-clock monitoring cheap enough to leave on.

## What I'd suggest

Here's the checklist I wish I'd had before I left:

- **Do a pre-trip check.** Before you go away, confirm the watchers are running, uploads have finished, and urgent messages have a route to reach you.
- **List the jobs you do without noticing**, and either hand them to an agent or accept the risk.
- **Check outcomes**: files received, emails answered, jobs completed. Don't settle for "sent" or "ran".
- **Watch all hours and read the threads**, not just the top-level messages during your working day.
- **Give agents the least access the job needs**, and have a different agent check the work.
- **Keep monitoring cheap**, so it only costs you something when there's actually something to see.

The agents didn't need to be smarter this week. They needed to stop assuming I'd be there to catch what they missed.
