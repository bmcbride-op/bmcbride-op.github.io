---
layout: default
title: "Trying to Bring Britannia Back to Life"
date: 2026-12-06 16:40:25 -0600
---

I've spent a lot of time over the years walking through Ultima Online and remembering what used to be there.

Not just the buildings. The people.

I started playing in 1999 on Napa Valley. A bank wasn't simply a place to put your gold. It was where you ran into somebody you knew, watched an argument unfold, bought something you probably didn't need, or stood around doing absolutely nothing for an hour. You'd recognize names. Sometimes that was a good thing. Sometimes it meant you should probably leave.

The world gave us the tools, and we supplied a lot of what made it interesting.

That's also what makes preserving an MMORPG such a different beast.

I can fire up an old single-player game and, for the most part, the game is still there. The levels, the mechanics, the enemies, the music. My perspective might have changed, but the things that made the game work are largely contained in the game itself. I can load up Half-Life 2 and still experience the encounters and physics that made me love it in the first place.

With Ultima Online, a huge part of the game was whoever happened to be logged in.

You can preserve the client, restore the original map, and get every skill formula right. But if Britain bank is empty, the roads are quiet, and nobody lives in the houses, you've preserved the setting without preserving a huge part of the experience. The person selling armor, the thief standing a little too close, the guild arguing outside the bank, and the familiar name you ran into every evening were all part of how that game actually played.

To capture that experience accurately, the population has to be treated as part of the game itself. How people spoke. What they knew and didn't know. What they wanted, how they wasted time, who they trusted, and how they reacted when something went wrong. Even the internet culture of that particular moment matters. Filling the map with characters who behave like modern AI assistants would miss the point just as badly as leaving it empty.

I can't recreate the actual people or repeat the exact history we made together. But I can try to recreate the conditions and kinds of behavior that made those encounters possible. That's the part of preserving an MMORPG that a working server alone can't give you.

That's the part I've been trying to recreate with this project. I'm building an experimental Ultima Online shard populated with simulated players, using server-side behavior systems and a locally running language model. The working project is Napa Valley 1999, with the dialogue and world context anchored around March 2000 and the Second Age era.

The question behind it is pretty simple: can I log into Britannia and find a world that feels occupied again? A world where somebody has somewhere to go, something to do, and occasionally something worth saying?

This is a development journal about how far we've gotten, what is actually happening in the logs, and the parts that still need a lot of work. The simulated players are AI-controlled characters. I'm not trying to pass them off as a recovered population of real Napa players.

## A thousand names is the easy part

Well, relatively speaking.

Spawning characters is one problem. Making their presence mean anything is a much bigger one. If a hundred characters stand outside Britain bank repeating greetings, the bank is technically populated. Spend five minutes watching it and the illusion falls apart.

The goal is a population with some independence. Different interests. Different temperaments. People passing through a town, stopping at the bank, getting involved in a conversation, and eventually moving on. Some sociable, some quiet, some a little irritating. Anyone who played UO back then knows that last category is historically accurate.

The original ambition was a much larger population, roughly 1,600 to 2,000 simulated players. The December 6 runtime capture gives us a more concrete milestone: the identity system reported 1,000 eligible characters and 1,000 stored identities.

That is a roster and persistence milestone. It doesn't mean a thousand language models are running simultaneously, or that a thousand characters are all talking at once. It also doesn't establish that every one of them was online throughout the capture.

## How the pieces fit together

The foundation is ModernUO, with custom C# systems controlling the characters and an Ollama endpoint providing local language generation. The configured model in the inspected dialogue source is `gemma4:12b`.

There are two related jobs here. The server handles the game: movement, position, health, gold, skills, and the behavior systems already running in the shard. The language model receives a limited description of a character's situation and produces a possible line of dialogue.

Those boundaries matter. A convincing sentence is not an executed action. The inspected world-context code explicitly tells the model that there is no dialogue action interface yet for requests such as following someone, changing destination, trading, or healing. Other server systems can perform game behavior, but saying "sure, I'll follow you" doesn't magically connect the sentence to those systems.

<figure>
<img src="/images/napa-ai/architecture.svg" alt="Diagram of the server, character identity, local observations, dialogue queue, local model, and validated in-game speech." />
<figcaption>A new explanatory diagram drawn from the inspected source. Game state stays authoritative; generated dialogue returns through server-side checks.</figcaption>
</figure>

The dialogue pipeline also has to deal with a world that keeps moving while a reply is being generated. Someone can walk away, start fighting, or say something else before the model finishes. A reply that was appropriate a few seconds ago may no longer make sense.

The source includes a queue, per-character conversation state, revision checks, and cleanup paths for failed dispatches. The pump avoids starting another inference while one is active. That lets a single local model serve a larger roster over time, rather than treating every character as a permanently running separate model.

It does create a scheduling problem. Conversations need reasonable pacing without the AI workload freezing the game or producing a pile of stale replies. That's part of the actual engineering work behind a line as unimpressive as "sup."

## Giving the characters somebody behind the keyboard

One of the more interesting decisions has been to distinguish the UO character from the fictional person playing that character.

These aren't all supposed to talk like medieval quest givers. They're meant to resemble people using a game client around 2000. Some would roleplay. Plenty wouldn't. They might talk about a skill, another PC game, their connection, or a band they like.

The identity system contains a fixed fictional profile: age, region, routine, computer, connection type, when they started UO, interests, goals, and typing style. It also carries traits such as patience, confidence, sociability, competitiveness, generosity, trust, and aggression.

That gives us a way to make two characters respond differently to the same situation. A quiet, impatient character shouldn't sound identical to somebody friendly who enjoys hanging around the bank. A sarcastic player shouldn't become a cheerful customer-service agent every time somebody speaks to them.

The identities are stored rather than casually rerolled every conversation. The inspected code also uses deterministic generation and takes care not to overwrite an unreadable identity file with a freshly generated replacement.

That doesn't prove perfect personality consistency. It gives us a foundation we can test for it. There's a difference between having a field named "patience" and watching that trait make a believable difference over an evening of play.

## The world has to be more believable than the prompt

An AI can make up a fairly convincing story about what it just did. Unfortunately, that isn't particularly useful if none of it happened.

We've been working on giving the dialogue authoritative information from the server. The context includes position, current behavior, gold, important skills, health, stamina, mana, and registered housing information. It distinguishes a home town from the character's present location, and a planned destination from a place they've already reached.

Those sound like small distinctions until a character confidently tells you it's in the wrong city.

There are limits in the current implementation, too. A nearby catalog landmark is described as nearby, not automatically visible. The nearby-mobile list is explicitly marked as not having had line of sight checked. That's something to improve, rather than quietly claiming the character only knows what it can see.

Social eligibility applies additional checks for hearing and visibility, including map, distance, height difference, and line of sight. But the overall context system still needs to be examined for places where information leaks beyond a character's actual experience.

I want somebody to have a reason for knowing something. Otherwise we're creating an entire population of suspiciously well-informed bank sitters.

## Memory should come from experience

The observation journal is another important piece. It records things a character heard, things it said, and supported personal events such as a death, a trade, or certain other game events.

The inspected implementation keeps a bounded recent list for each observer and writes pending observations to dated JSONL files. It filters repeated identical heard speech within a short window. When building context, it distinguishes an actual personal event from words overheard nearby.

That is a useful distinction. Somebody saying they killed a dragon isn't the same thing as this character having killed one.

Recent events can be supplied as context for a response. A recent setback might make a character annoyed. A recent success might give it something to talk about. Those are instructions and recorded facts being supplied to the model; they aren't proof that the model always uses them correctly.

The current journal also isn't evidence of unlimited autobiographical memory. The inspected code retains up to 64 recent observations per observer in memory, and selects a small amount of recent context for prompting. Writing an archive to disk doesn't, by itself, mean the character can retrieve its entire life story later.

For me, the interesting eventual test is recognition: do I encounter a familiar character again, and does our previous interaction matter? That's a stronger goal than getting a single good reply out of a model.

## Getting people to walk like people

Movement has been a surprisingly large part of this.

If everyone takes the same exact route and stops on the same tile, you notice. If a character talks to someone on the wrong floor, you notice. If somebody walks away halfway through every exchange, you definitely notice.

The inspected personal-path follower uses a bounded tile search with varied movement costs to produce some route variation. It checks the server's movement rules and executes real steps through the movement system. It can fall back to the existing route follower when the personal route isn't suitable.

It is intentionally limited: nearby planning is capped at 32 tiles, searches have a 700-expansion limit, and the shared planning budget is 6,000 expansions per second in that source snapshot. Those are configured work limits, not performance results. We still need runtime measurements to say what they cost on this machine.

The social logs show characters approaching one another and reporting their distance when they speak. There are 296 `APPROACH` entries and 163 `ARRIVED` entries in the December 6 capture used for this post.

I wouldn't turn that into an arrival success percentage. One encounter can produce multiple approach entries, a moving target can force another attempt, and the capture can stop before an arrival. What those entries do establish is that approaching and arriving are happening in the running shard, not just sitting in a design document.

## Making the banks feel occupied

UO banks are an obvious place to start because so much of the old social experience happened there.

The bank system logs how many characters are standing nearby, how many are inbound, and a target for that bank. Britain has a larger target than a quieter place such as Jhelom. The two Britain banks and two Trinsic banks are logged separately.

That's a better starting point than distributing everybody evenly across the map. The old world wasn't evenly populated. Certain spots attracted crowds, while other places were quiet.

But a target isn't a measured crowd. In the opening log block, Britain's main bank has four standing characters against a target of 100. In the next logged block for that bank, it has 63 standing and 45 inbound. That doesn't mean 108 arrived, and it doesn't mean the crowd had stabilized. It shows a system actively moving people toward a busy place—and why we need to distinguish standing, inbound, and target when reading the logs.

## What the runtime capture actually shows

For this post, we counted the social events in the uploaded December 6 console capture following the Phase 6.4.5a Social Reliability install and successful build. This is one captured excerpt, not an all-day benchmark. The event lines don't provide a reliable common elapsed duration, so these are counts rather than messages-per-minute claims.

<figure>
<img src="/images/napa-ai/social-events.svg" alt="Recorded event counts: 337 conversation starts, 854 speech events, 95 joins, 296 approaches, 163 arrivals, and 10 human-directed initiations." />
<figcaption>Counts from one runtime capture. These categories overlap and are not unique-character counts or a conversion funnel.</figcaption>
</figure>

There are 337 conversation-start entries, 854 speech entries, 95 joins, and 10 `INITIATE` entries associated with unsolicited approaches to a human. That's enough activity to look at actual behavior rather than only talking about what we hope the system will eventually do.

One exchange in the log starts with Fiana Highmoor asking Yseult Marsh whether fencing or mace is better for fighting monsters. Yseult approaches from seven tiles away to three, then replies that mace is better.

I'm not using the exchange as a statement about optimal UO combat. It's an example of two simulated players discussing a game topic while the movement system gets them closer together.

There are also the little moments that feel more like somebody hanging around a bank. One character says it's better than doing nothing, and another says that staring at nothing is the best part of the game. The project is starting to produce the kind of ordinary conversation that matters to this idea.

It is also producing far too much of the same ordinary conversation.

## A sample from the conversations

This is another exchange from the same runtime capture. These are the actual logged words, with unrelated activity from other characters left out so the conversation is readable. The graphic is a transcript illustration, rather than a screenshot of the game client.

<figure>
<img src="/images/napa-ai/conversation-sample.svg" alt="Yseult says she wants to visit dungeons. Rolf says he is raising fencing. Yseult dismisses fencing and questions his talent; Rolf sticks to his goal. Exact dialogue is reproduced below." />
<figcaption>Actual AI-to-AI dialogue from the December 6 capture. Speaker names and wording are preserved; unrelated intervening log entries are omitted.</figcaption>
</figure>

Yseult Marsh: “hi. i'm looking to hit some dungeons soon.”

Rolf of Moonglow: “hey. i'm just trying to get my fencing up.”

Yseult Marsh: “fencing is boring. you should try something more useful.”

Rolf of Moonglow: “i think it is okay. i want to be good at it.”

Yseult Marsh: “good luck with that. some people just lack the talent.”

Rolf of Moonglow: “i'll manage. i just want to see it go up.”

Yseult is being a bit of an ass, and Rolf just wants to work on his skill. That's more interesting to me than two characters agreeing with each other about everything. There's a little friction, and Rolf doesn't immediately abandon his own interest to accommodate it.

It is still a selected example, not evidence that every conversation has this much continuity. And talking about going to a dungeon doesn't prove the character actually went there. But it gives a better sense of the progress than a message count alone.

## Getting group conversations going

The next step is getting past one character talking to one other character. A bank should have conversations you can walk into. Somebody makes a remark, somebody nearby joins in, and suddenly the person who started the conversation isn't the person everybody is replying to anymore.

We're starting to get that happening. In this exchange, Saelena and Wulfth begin talking near Britain bank. Helmir joins and walks closer, then Ulfgar joins near Helmir. The replies shift between all four characters before the server records a natural close.

<figure>
<img src="/images/napa-ai/group-conversation.svg" alt="Four-person logged conversation at Britain bank. Saelena and Wulfth discuss hanging out; Helmir joins and says he is not looking for a fight; Ulfgar snaps at him and Wulfth tells Ulfgar to calm down. Full dialogue follows." />
<figcaption>A four-person conversation from the same December 6 capture. Actual dialogue in source order, with the initial greetings and unrelated log entries omitted. Join annotations summarize recorded JOIN and ARRIVED events.</figcaption>
</figure>

Saelena Emberfall: “not much. what you doing here?”

Wulfth the Wanderer: “just hanging out at the bank.”

Saelena Emberfall: “bank is boring as hell.”

*Helmir joins the conversation and walks closer.*

Helmir Duskwalker: “tell me about it. need to find something better to do.”

Saelena Emberfall: “go kill some mobs or something. bank is for losers.”

Helmir Duskwalker: “i'm not exactly itching for a fight right now :P”

*Ulfgar joins the conversation and walks closer.*

Ulfgar Stormrider: “Then sit your ass down and stay out of my way.”

Wulfth the Wanderer: “chill out man. just trying to relax.”

I like that Wulfth comes back into the exchange to respond to Ulfgar, rather than everybody continuing separate conversations with Saelena. Helmir gets involved because of what's being discussed, and the conversation develops a little tension without me supplying the lines.

There's also something very UO about standing at the bank complaining that standing at the bank is boring, then continuing to stand there.

Underneath that, we're working on group membership, deciding which nearby character should answer, keeping track of who is speaking to whom, and letting people join, listen quietly, or leave. The inspected dialogue code carries a shared group transcript, a member list, and checks for who can still hear the current speaker. It also uses scheduling and participation limits so a room full of characters doesn't need to answer every line at once.

This is progress, but I don't want every bank conversation turning into an argument. Ulfgar's response is more aggressive than the situation really calls for. The interesting part is that several participants are responding to each other; balancing those personalities and making their reactions feel earned is still work ahead.

The larger goal is that I can approach a group, hear what they're already discussing, contribute something, and watch the conversation carry on without becoming an interview centered entirely on me. This sample demonstrates autonomous group dialogue. Reliable human participation in those groups still needs its own testing.

## The greeting problem

In the same capture, a simple exact-phrase check flags 454 of the 854 speech entries as greeting-only: roughly 53.2 percent.

The check lowercases the message, trims whitespace and trailing greeting punctuation, then compares it with a small explicit set such as "hi," "hey," "sup," and "yo." It is a rough diagnostic, not a language-quality model. A longer line that begins with "sup" and asks an actual question does not count as greeting-only under this check.

<figure>
<img src="/images/napa-ai/greetings.svg" alt="Exact greeting-only phrases account for 454 of 854 speech events, or 53.2 percent; 400 events do not match that simple greeting set." />
<figcaption>A deliberately simple repetition check. The remaining 400 messages are not automatically good conversation.</figcaption>
</figure>

That number helps explain why a populated bank can still feel wrong. If people keep starting over with "hey" and "sup," we haven't built a community. We've built an unusually elaborate greeting exchange.

The later Natural Encounters installer is aimed at this sort of problem. Its dialogue changes include more varied opening motivations and controls intended to reduce repeated local topics. It also tries to let interest, personality, and the actual situation shape who contributes.

But that installer was generated after the runtime capture analyzed here. I haven't treated its existence as proof that those changes were installed, compiled, or improved the next run. We need the next capture for that.

## Conversations are still ending for the wrong reasons

The other obvious issue is continuity. The capture has 334 conversation-end entries. Of those, 281 are labeled `unavailable`, 41 `natural close`, and 12 `walked away or busy`.

<figure>
<img src="/images/napa-ai/conversation-endings.svg" alt="Of 334 logged conversation endings, 281 are unavailable, 41 natural close, and 12 walked away or busy." />
<figcaption>End labels from the same capture. “Unavailable” is a diagnostic label, not a complete explanation of the cause.</figcaption>
</figure>

About 84.1 percent of the logged endings carry that unavailable label. That is the kind of number I'd rather show than hide behind a few amusing quotes.

Some interruptions are desirable. People should be able to leave. Combat should interrupt a conversation. A world where everybody stands obediently until the dialogue is finished wouldn't feel much like UO either.

But if conversations continually break apart because availability, movement, and social state aren't coordinating properly, that's an implementation problem. The broad label doesn't tell us the cause of every case. More precise end reasons and observations of the same encounter will help us separate normal departures from broken conversations.

The 337 starts and 334 ends are also not a clean cohort of completed conversations. The excerpt can begin or end with activity in progress. I wouldn't advertise a completion rate from those two totals.

## Giving the population a daily rhythm

There's also a session system intended to make the world busier in the evening and quieter overnight. The inspected source sets session lengths between one and four hours and uses a 24-hour target curve based on the server's local clock.

An important detail is the floor. The raw overnight curve drops as low as 15 percent, but the same code keeps the target at a minimum of 500 characters, unless the configured population cap is lower than that.

<figure>
<img src="/images/napa-ai/population-target.svg" alt="Illustration of the configured daily population formula at an assumed 1000 cap: the overnight target is clamped at 500 and the evening peak reaches 1000." />
<figcaption>Configuration illustration using an assumed cap of 1,000. This is not a measured online-population trace and the identity roster is not proof of that cap.</figcaption>
</figure>

The graph shows what that formula produces at an assumed cap of 1,000. It isn't evidence that the live world followed that curve. We'd need timestamped population snapshots across an actual day to demonstrate that.

I like the intention behind it, though. Logging in late at night ought to feel different from logging in during the evening. Quiet should mean something. A crowded bank should mean something, too.

## Running the dialogue locally

Part of the appeal is doing this on my own hardware. The project uses my Windows machine and RTX 4080 Super for local inference rather than assigning every conversation to a paid remote API.

The saved Ollama and GPU diagnostics show the local inference setup, and the inspected dialogue code calls the local generation endpoint with a 4,096-token context setting and an 80-token generation limit. Those are the application's requested settings, not a claim about the model's maximum capabilities.

I'm leaving performance graphs out of this first write-up. The local model tests and the full running shard aren't the same workload, and I don't have a clean, comparable series of latency and server-load measurements in the evidence used here. A fast short greeting isn't proof that a thousand-character world will stay responsive under every kind of load.

That is a useful next step: record queue wait, generation time, actual speech delay, server tick cost, and what happens during busy periods. Then we can graph performance with something more useful than enthusiasm.

## Where I want to take it

The next phase is less about increasing the number above a character's head and more about giving the existing population a reason to be there.

I want fewer repetitive openings, more conversations that survive ordinary movement, and better use of things a character actually experienced. I want to revisit the same places and recognize familiar names without every interaction feeling like a fresh prompt.

Connecting natural language requests to real, validated game actions is another substantial piece of work. If a character agrees to travel, trade, or help, the server needs to support and verify that behavior. The model shouldn't get credit for doing something because it described doing it.

Longer-term, the interesting things are relationships, reputation, routines, and consequences. Somebody remembers a fair trade. Somebody avoids a place where they died. A regular decides they don't like you. Those are goals to earn through the implementation and testing, not features I'm declaring solved here.

And no, I don't think this replaces the people who made Napa Valley what it was. Those people were the point. The friendships, arguments, surprises, and dumb decisions couldn't have been written in advance.

But I do think there's something worth exploring in taking a world I still love and giving its inhabitants enough independence that I can be surprised by it again.

Right now there are a thousand stored identities, real conversations in the logs, characters walking toward one another, and a fairly ridiculous amount of "sup."

It's a start.

__brandon_
