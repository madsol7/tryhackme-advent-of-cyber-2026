# Day 16 – Advent of Cyber 2026

## Challenge overview

**Room:** Footprints in the Snow

**Topic:** Log Analysis

**Difficulty:** easy

**Date completed:** 16 December 2026

## Objectives ##
- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks
# Study notes
SSH is a protocol that allows users to securely connect to another computer over a network. System administrators use SSH every day to manage servers, update software, transfer files, and troubleshoot machines without physically being in front of them.

When someone connects through SSH, the server asks for proof of identity. This process is called authentication. The user provides credentials, usually a username and password, and the SSH server checks whether they are correct. If the credentials match, access is granted. If they do not, the login attempt is rejected.
Connecrion -> Username -> Password -> Verification -> Access
## Password Authentication vs Key Authentication
Two common ways SSH verifies uses are: password authentication and Key Authentication
Password authentication relies on a secret phrase that the use remembers, the problem is that passwords can be guessed, weak resused, common gives attackers a chance to break into accounts using repeated attempt.

SSH key authentication is where the user proves their identity using a pair of cryptographic keys. A private key kept secret by the user and a public key stored on the server. Because the private key cannot realistically be guessed, this method is much harder to attack.

## Why Attackers Target SSH
SH is valuable to attackers because a successful login gives them a real account on the system. Unlike some attacks that only exploit a single application, an SSH compromise can provide a remote command line where attackers can explore files, steal information, install tools, and move deeper into a network.
## Brute force Attacks
The success of this attack depends on several factors:

Password strength: Short and common passwords are much easier to guess
Password reuse: A leaked password from another service may also work on SSH
Available information: Knowing usernames or organisation details helps attackers narrow their guesses
Automation: Tools like Hydra can perform thousands of login attempts much faster than a human
