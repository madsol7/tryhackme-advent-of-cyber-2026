# Day 13 – Advent of Cyber 2026

## Challenge overview

**Room:** Neighbourhood Watch

**Topic:** SOC Fundamentals

**Difficulty:** easy

**Date completed:** 13 December 2026

## Objectives ##
- Explain what a Security Operations Centre (SOC) does
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off
## What I learned / Personal reflections
- Treat every alert as something to check, not something already proven. Both detections fired properly, yet one turned out to be everyday activity.
- Looking at the surrounding circumstances  can settle a lot. One glance at the planned maintenance times explained the scary-sounding generator warning.
- Each step from recorded activity to confirmed security problem has to be earned with proof.
- An approved-destinations list has a weakness if it uses domain names while the logs show IP addresses. If the two can't be matched, malicious traffic has room to hide.
- A suspicious-looking clue, like a test admin login just before trouble starts, only points you where to look. It doesn't establish wrongdoing on its own.
- When passing a case on, don't blame anyone without proof. A false suspect can send your colleague down entirely the wrong path, which is worse than leaving the question open.
