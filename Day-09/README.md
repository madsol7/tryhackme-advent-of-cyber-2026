# Day 09 – Advent of Cyber 2026

## Challenge overview

**Room:** Next door neighbour

**Topic:** Web - IDOR

**Difficulty:** easy

**Date completed:**  December 2026

## Objectives ##
- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything
## What I learned
Websites store data in numbered slots, Insecure Direct Object Reference is when the site fetches whatever number you ask for without validating that it is yours, the only way
to avoid IDOR is for the site totheck whether the accout belongs to thr person searching it every time
## Personal reflection
I found this room straightforward and a great intro to idor
