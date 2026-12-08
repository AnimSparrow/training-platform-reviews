<p align="center">
  <img src="../assets/03-cyberbit-classic-retrospective-banner.svg" width="900" alt="Cyberbit Classic: Retrospective">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PLATFORM-Cyberbit-1a0633?style=for-the-badge&labelColor=FF2A6D">
  <img src="https://img.shields.io/badge/FORMAT-Live--Fire_Cyber_Range-1a0633?style=for-the-badge&labelColor=A479C4">
  <img src="https://img.shields.io/badge/OVERALL_SCORE-7.61%2F10-1a0633?style=for-the-badge&labelColor=00F0FF">
</p>

# Cyberbit Classic: Retrospective

> Three years, 33 live-fire runs, 21 scenarios. A look back at the platform before it moved to Cyberbit Readiness.

## Overview

Cyberbit acquired RangeForce in September 2025, and the two platforms are now becoming one: Cyberbit Readiness. By December 2026 every live-fire exercise we used had been migrated to the new experience. Before the old platform disappears, this review looks back at it, based on more than three years of regular use.

In this review, "Cyberbit Classic" means the original platform: the live-fire catalogue, the mission screen with findings and actions, and the old debrief. The new Cyberbit Readiness experience gets its own, separate review.

> [!NOTE]
> **TL;DR:** Cyberbit Classic had some of the most realistic live-fire exercises we've played anywhere: real commercial tools, enterprise networks with several segments, attacks modelled on real threat groups, and investigations that went well beyond the SIEM. The library was huge and the debrief, including a full written walkthrough, was excellent. What held it back was everything around the investigation. Findings were forms you could partly guess, remediation checks were slow, firewall actions worked differently in every scenario, only one analyst could use a machine at a time, and roughly one session in ten had missing data. Superb content, clunky mechanics.

<p align="center">
  <img src="../assets/03-cyberbit-classic-retrospective-scorecard.svg" width="780" alt="B.R.E.A.C.H. scorecard: overall 7.61 out of 10">
</p>

> [!NOTE]
> **No spoilers.** This review says nothing about attack techniques, tools or indicators from any scenario. Scenario names are taken from the public catalogue. Cyberbit's walkthrough documents are proprietary, so we describe what they contain but don't quote or show them.

## Our History With the Platform

| | |
|---|---|
| Period | March 2023 to June 2026 |
| Live-fire runs in my history | **33**, across **21** different scenarios |
| Median score | **94** / 100 |
| Runs scored 90 or more | 21 of 33 |
| Runs scored below 60 | 5 of 33 |
| Other sessions | over 200 shorter labs, quizzes and course units |
| Live-fire catalogue on 1 December 2026 | 85 cards: 83 scenarios and 2 onboarding exercises |

Runs that were booked but never played are left out. My history also includes sessions booked by teammates, because the platform records everyone who took part.

The spread of scores tells its own story. Our weakest runs were mostly first attempts. On repeat runs we usually scored above 90, partly because we got better and partly because, the second time round, you already know what the scenario wants. More on that [below](#what-wears-thin).

As in our other reviews, the team came in with plenty of live-fire experience. On this platform we usually played in groups of four or five.

<p align="center">
  <img src="../assets/03-cyberbit-classic-retrospective-catalog.png" width="900" alt="The Cyberbit live-fire catalogue on 1 December 2026: 85 exercises">
</p>

## How a Session Works

1. **Book a slot.** Exercises are booked in advance, solo or for a group.
2. **Pick a tool set.** Most scenarios come in two or three configurations of the same enterprise network, each with a different security stack. One might use Check Point and ArcSight, another Palo Alto, Splunk and Cortex, a third QRadar. The tool filter in the catalogue lists 29 products, from Splunk, QRadar, Sentinel and Elastic to CrowdStrike, Carbon Black, Microsoft Defender, FortiGate and Kubernetes.
3. **Read the briefing and the network map.** Every scenario starts with a short story and a map of the network: user, server, DMZ, database, SIEM and VPN segments, with the tools available in each.
4. **Investigate from an individual jump host.** When the environment starts, every analyst gets their own entry point into the network: an individual jump host, from which you connect to the machines and the security tools. The jump hosts come with analysis toolkits already installed, such as Sysinternals and Eric Zimmerman's tools.
5. **Submit findings.** You pick the type of finding from a menu and fill in the required fields.
6. **Remediate.** You perform containment and eradication on the live hosts and tools, then click "check my actions". The platform verifies all actions in one batch.
7. **Finish the mission and take the quiz.** The quiz covers the scenario, and often goes a step further: how the technique works, or which threat group is known for it.
8. **Read the debrief and the walkthrough.**

<p align="center">
  <img src="../assets/03-cyberbit-classic-retrospective-network.png" width="700" alt="One of the network configurations: enterprise network with Palo Alto, Splunk and Cortex">
</p>

## What Holds Up

**Realism.** This is where Cyberbit Classic was strongest. The tools are the real commercial products, not look-alikes. The networks look like a mid-sized company, with segments, firewalls and a DMZ. The attacks follow real threat groups' tradecraft, and file names, addresses and hostnames change between runs. Many scenarios chain several attack vectors together. In my day job I've analysed real incidents that combined as many as five, and these scenarios felt like the same kind of work.

**Investigations go beyond the SIEM.** This is the part we missed most in [Live Breach](02-tryhackme-live-breach-deep-dive.md). A typical Cyberbit scenario has you move between the SIEM, the EDR, firewall logs, the hosts themselves and other servers in the network. In many scenarios you also have to take the dropped files apart on an analysis station to understand what they actually did. You don't just find a payload and delete it.

**A huge library with real range.** 83 scenarios at the end, on three difficulty levels, from two hours to six. There are short single-host exercises for juniors and long, multi-stage incidents for experienced teams. Our favourite for teaching was Delhi: one machine, one big incident, and a great tour of Windows investigation basics. We ran it several times with new people.

**The debrief and the walkthrough.** After each mission you get a debrief: total score, mission points by phase (detection and analysis, response, remediation), quiz results, time used, and the MITRE ATT&CK techniques and NICE work roles the scenario covered. On top of that, Cyberbit provides a full written solution for each scenario. For the scenario we checked it runs to around 80 pages: the attack flow, the investigation step by step with screenshots, every finding and action with its expected answer, the quiz and the SIEM queries used. That's the best learning material we've had from any range. You can go back after a session and see exactly where your path diverged from the intended one.

**The quiz connects to threat intelligence.** Questions don't just check what you found. They ask you to tie the behaviour to a threat group, or explain how to prevent it. It's a small thing, but it gets analysts into the habit of thinking about who is behind an attack, not only what happened.

<p align="center">
  <img src="../assets/03-cyberbit-classic-retrospective-debrief.png" width="780" alt="Debrief of one of our last sessions: total score 95 out of 100">
</p>

## What Wears Thin

**Findings are forms, and forms can be gamed.** You don't describe what you found in your own words. You choose a category from a menu and fill in the fields. Worse, checking an answer told you when a category was right, even before the rest was complete. That narrows the search a lot. A team that wants to cut corners can probe the menu until something sticks and then look only for that. It made the more creative analysts lazy, and it made the score less meaningful.

**Remediation checks are slow and all-or-nothing.** All actions are verified together when you press the button. The check can take a while, and you have to wait for it to finish before you can run it again. If you fix one thing, you wait for the whole batch again.

**Firewall actions were a lottery.** Every scenario seemed to expect blocking in a slightly different way: a different firewall vendor in each tool set, sometimes more than one firewall, different directions and rules. From the walkthroughs, it looks like the platform tests whether the traffic is actually blocked from a specific host, rather than reading the rule you created. That's fair in principle, but it means a rule that looks right on screen can still fail, and nothing tells you why. In the end we often skipped firewall actions altogether. In the session shown above, the two tasks we left undone were in the Response phase.

**Hints aren't worth their cost.** Hints cost a percentage of your score, and in our experience they were often vague or pointed to something we already knew. We stopped using them early on.

**One analyst per machine.** In most scenarios, a machine in the network can hold only one analyst session. If someone else logs in, the first person is thrown out. A few machines allowed several sessions, but that was rare. With four or five people, you have to agree who works on which host, and the platform gives you nothing to help with that: no shared timeline, no team chat, no way to watch someone else's session.

**About one session in ten had a gap.** Usually the platform worked as it should. Roughly once in ten sessions, though, something was missing: a piece of the logs, data that never arrived, or a service that didn't start. It was never critical, but it was frustrating, because on a realistic range you can't tell whether a missing log is part of the scenario or a fault.

**Repeat runs test memory.** Scenarios can be replayed, which is great for onboarding new people. But once you've played one, your second score says more about your memory than your skills. With 83 scenarios this is less of a problem than on a small library, as long as you keep picking new ones.

## How Many People Do You Need?

Four or five analysts was our sweet spot. Because everyone starts on an individual jump host, parallel work is easy as long as you split hosts up front: one person on the SIEM and network, one or two on the endpoints, one on file analysis, and one owning findings and actions. Fewer than four and the longer scenarios become a race against the clock. More than five and people start throwing each other off machines.

## Cyberbit Classic vs Live Breach

The two platforms ended up with very similar overall scores, for opposite reasons.

| | Cyberbit Classic | Live Breach ([Deep Dive](02-tryhackme-live-breach-deep-dive.md)) |
|---|---|---|
| Overall | **7.61** | **7.44** |
| Strongest at | Realism, depth beyond the SIEM, library size, written walkthrough | Response mechanics, teamwork features, a modern and smooth workflow |
| Weakest at | Findings as forms, firewall actions, one analyst per machine, stability | Clean telemetry, SIEM-only investigations, small library |
| Best for | Experienced teams who want depth and variety | Teams who want to practise coordination on a realistic incident |

If you could put Cyberbit's scenarios on Live Breach's mechanics, you would have something close to the ideal training range.

## B.R.E.A.C.H. Score

| | Dimension | Weight | Score | Why |
|:---:|---|:---:|:---:|---|
| **B** | Believability | High ×6 | 9 | Real commercial tools, enterprise networks and multi-vector attacks modelled on real threat groups. The most realistic range we've used. |
| **R** | Response mechanics | High ×6 | 6 | Real actions on live hosts, but findings are guessable forms, checks are slow and batched, and firewall actions are inconsistent. |
| **E** | Ensemble | Medium ×2 | 7 | The environment gives every analyst an individual jump host, so a team of four or five can work in parallel from the start. Most machines take only one session at a time, and there's no shared timeline or chat. |
| **A** | Approachability | Low ×1 | 9 | 83 scenarios, three difficulty levels, a choice of tool sets and ready-made toolkits on every host. Hints are weak. |
| **C** | Closure | Medium ×2 | 9 | A clear debrief plus a full written walkthrough for every scenario. The best learning material we've had from a range. |
| **H** | Hassle-free | Low ×1 | 6 | Usually stable, but about one session in ten had missing data or a service that didn't start. |

### Overall score: 7.61 / 10

| Tier | Weight | Scores | Weighted subtotal |
|---|:---:|---|:---:|
| High | ×6 | Believability 9, Response 6 → sum 15 | 90 |
| Medium | ×2 | Ensemble 7, Closure 9 → sum 16 | 32 |
| Low | ×1 | Approachability 9, Hassle-free 6 → sum 15 | 15 |

`(90 + 32 + 15) / 18 = 137 / 18 = 7.61`

> [!TIP]
> The content is close to perfect. Everything that pulls the score down is about mechanics: how findings are submitted, how actions are checked, and how many people can work at once. Those are exactly the things a platform rebuild can fix. Whether Cyberbit Readiness does is the subject of our next review.

## Who Is This For?

- **Experienced SOC and IR teams** who want realistic, multi-stage incidents that go beyond the SIEM.
- **Teams that work with commercial security tools** and want to train on the same products, or on the ones they're about to buy.
- **Team leads onboarding new analysts.** Short single-host scenarios and the written walkthroughs make a good teaching path.
- **Analysts interested in threat intelligence.** The quizzes push you to connect behaviour to threat groups.
- **Less useful for:** teams that mainly want to practise coordination, since the platform has no collaboration features, and complete beginners, who should start with the shorter labs and courses first.

## Lessons Learned

- **Split hosts before you start.** Agree who works on which machine, or you'll keep throwing each other out.
- **Don't game the findings menu.** It's tempting, but you'll learn the menu, not the incident.
- **Do the firewall actions last,** and read the scenario's expectations carefully. Don't let them eat your time.
- **Save the remediation check for the end of a batch,** not after every single action.
- **Read the walkthrough after every session,** even when you scored well. It's where most of the learning is.
- **Use repeat runs for teaching, not for scoring.** Pick a new scenario when you want to measure the team.

## Verdict

Cyberbit Classic was the most realistic live-fire range we've used: real tools, real-looking networks and attacks that made you work across the whole estate, not just the SIEM. The debrief and the written walkthroughs made every session a lesson. What it lacked was modern mechanics. Findings were forms, remediation checks were slow, firewall actions were a lottery and the team had no shared timeline or chat. We'll miss the content. We won't miss being thrown off a machine by a teammate. Next up: how Cyberbit Readiness handles the same scenarios.

## Methodology

**B**elievability · **R**esponse mechanics · **E**nsemble · **A**pproachability · **C**losure · **H**assle-free. Weights: High ×6 (B, R), Medium ×2 (E, C), Low ×1 (A, H).

Full definitions and the reasoning behind the weights are in the [B.R.E.A.C.H. methodology](../Readme.md#methodology-breach-score).

---

<p align="center">
  <a href="../Readme.md">
    <img src="../assets/more_reviews.svg" width="470" alt="More platform reviews">
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/animsparrow">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://tryhackme.com/p/Animsparrow">
    <img src="https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe"/>
  </a>
  <a href="https://www.credly.com/users/karol-wroblewski.65e1a9b0/badges">
    <img src="https://img.shields.io/badge/Credly-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/>
  </a>
</p>
