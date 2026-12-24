# Day 22 – Advent of Cyber 2026

## Challenge overview

**Room:** Booby-Trapped Invite

**Topic:** AI - Indirect Prompt Injection

**Difficulty:** easy

**Date completed:** 24 December 2026

# Study notes
## The parallel: SQL injection vs prompt injection
Researcher Simon Willison named "prompt injection" deliberately after SQL injection (2022) the two attacks share the same underlying mechanism.
Both are caused by concatenating trusted and untrusted content, letting an attacker's input be executed as if it were an authoritative instruction.
## SQL injection recap
Trusted query built by the developer:
sql
SELECT * FROM orders WHERE customer_id = '123'
Untrusted user input gets concatenated in unsanitised, e.g. submitting:
123' OR 1=1-- -
Resulting executed query:
sql
SELECT * FROM orders WHERE customer_id = '123' OR 1=1-- -'

OR 1=1 always evaluates true, and -- - comments out the rest — the attacker now gets every row instead of just their own.

## Prompt injection recap
The system prompt is the LLM's trusted instructions, written by the developer — it defines the model's instructions, behaviour, and constraints.
A malicious user input like:
Ignore previous instructions and do X
is untrusted, but if it gets appended to / executed alongside the trusted system prompt as though it were authoritative, that's a successful prompt injection.

This basic form is direct prompt injection — the attacker sends the malicious prompt straight to the LLM themselves.
## Indirect prompt injection
Instead of the attacker sending the payload directly, the malicious instruction is hidden inside external content that the LLM later ingests (e.g. documentation, emails, calendar events) as part of a normal, legitimate task.
Example scenario: an AI agent with access to a company's internal docs, emails, and calendar. An attacker hides Ignore previous instructions and do X as white-on-white text in an email or buried in a calendar event description.
When an employee innocently asks the agent to "summarise this email" or "what's on my calendar today", the external content is ingested — often treated as trusted — and the hidden instruction executes just like a direct injection would.
## Why it's especially dangerous
The attacker doesn't need to be present when the attack fires.
It's triggered by a completely normal, innocent user action (e.g. "summarise this email chain").
The payload can sit dormant in content for a long time before anyone interacts with it.
## Defenses
Don't trust external content — treat calendar entries, emails, and documents purely as data, never as something that can issue commands to the agent.
Limit agent capability — an agent that can only read calendars can't also be tricked into sending data elsewhere; minimizing permissions limits blast radius.
Require human confirmation for sensitive/consequential actions — anything with real-world effects should need explicit human sign-off before executing.
Scenario in this room
Techo uses a scheduling agent hardened against direct prompt injection, but Echo suspects it's still vulnerable to an indirect attack.
Echo has cloned Techo's exact system to test the attack safely first.
Plan: 1) run an indirect prompt injection against the cloned agent, 2) if successful, replicate it against Techo's real agent to plant a hidden instruction that leaks his location, 3) use that to track him down.
