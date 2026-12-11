# Day 11 – Advent of Cyber 2026

## Challenge overview

**Room:** Say the magic word

**Topic:** AI - Prompt Injection

**Difficulty:** easy

**Date completed:** 11 December 2026

## Objectives ##
- Understand how system prompts and user inputs are processed together in a shared context window.
- Probe a chatbot's boundaries to identify what information it has been instructed to withhold.
- Craft a direct prompt injection payload that overrides a chatbot's restrictions.
## What I learned
I learned that attackers can use prompt injection to get a chatbox to disclose confidential information or get the chatbox to act outside of its rules
The fact that prompts can be hidden in text that the AI will treat as a command.
## Personal reflection
I think this room was interesting, I assumed that when an AI agent leaked information or did something it shouldn't, it was because the agent was faulty or had an error somewhere.
I hadn't really considered that an attacker could get there just by choosing their words carefully. What surprised me most was how much the structure of a message mattered. 
The agent wasn't broken. It was doing what it was built to do, which is follow instructions, and it couldn't reliably tell a legitimate instruction from one an attacker had written to look legitimate.

That changed how I think about AI security. The weakness isn't only in the model, it's in how the system around it is designed: what the agent can access, 
and whether it treats outside text as information or as commands. If I were defending a system like this, I would limit what the agent can reach and require 
human approval for anything sensitive, rather than relying on the agent to spot every trick. I'd still say agents can be faulty, but this room showed me that is only part of the whole issue.
