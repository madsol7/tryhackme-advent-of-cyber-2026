# Day 12 – Advent of Cyber 2026

## Challenge overview

**Room:** Last Cookie Standing

**Topic:** Web - Race conditions

**Difficulty:** hard

**Date completed:** 12 December 2026

## Objectives ##
- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.
## What I learned
In this room I learned about that timig can result in an action happening more than once when it should not,
this is when multiple requests are set before the application has updated its state
## Personal reflections
I didn't realise how much timing could matter in security. Using the portal I could try to request another token
but it was not successful because I clicked at different times. I got stuck running the script because I pasted the Python code
into the terminal. I learned that I had to save it in a file with nano and then run it with python3.
My main takeaway from this room is that the backend has to check and update in one step, so two requests can't both get through.
