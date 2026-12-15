# Overheard at Breakfast — CTF Writeup

**Category:** OSINT / Hashing
**Difficulty:** Easy
**Points:** 60

## Challenge Description

A screenshot of a Slack-style conversation was provided, showing an exchange between two users, "Ponzi – Influencer" and "Lambo!", chatting at a hotel resort (Byte Lotus Hotel). The goal was to extract enough identifying information from the conversation to locate a hidden online account and retrieve a flag.

## Analysis

The conversation initially reads as small talk, but a closer read (as hinted by the in-game social post: *"y'all need to actually READ what they said, not just skim it"*) reveals two deliberately placed clues from "Lambo!":

1. An email address, shared directly in the chat:
   ```
   lambobytelotushotel@gmail.com
   ```

2. A vague but pointed detail about a discontinued tool: *"a free tool that let me upload my profile and link other media accounts... started with a **G**"* — a strong pointer toward **Gravatar**, a globally recognized avatar/profile service whose name starts with G and which links other social accounts to a public profile page.

The challenge's category tag — **Hashing** — confirmed the intended path: Gravatar generates profile URLs by taking the **MD5 hash** of a lowercased, trimmed email address.

## Steps to Solve

**1. Hash the email address using MD5:**
```bash
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

**2. Visit the resulting Gravatar profile:**
```
https://www.gravatar.com/<hash>
```

This resolved to a public Gravatar profile for a user going by **"Lam-boh"**, confirming the connection between the chat handle and the real-world (in-game) identity.

**3. Read the profile bio/about section**, which contained a congratulatory message and an encoded flag:
```
Funny thing about email hashes, they follow you places you didn't expect. 
Glad you found the right corner of the internet! Here is your prize: 
VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

**4. Decode the Base64 string:**
```bash
echo "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

## Flag

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

## Key Takeaway

Gravatar profiles are indexed purely by the MD5 hash of an email address — no account credentials or guessing required. Any email address someone shares (even casually, in a chat screenshot) can be used to look up a potentially public Gravatar profile, which may unintentionally link other social media accounts. This is a good real-world OSINT lesson: email addresses are far more "discoverable" via hashing-based services than most people realize.
