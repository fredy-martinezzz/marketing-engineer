# Learning log

## Step 1: Set up Claude Code and this repo

**1. Why is `.env` listed in `.gitignore`?**
`.env` is where API keys will go. Listing it in `.gitignore` tells Git to skip it, so the keys aren't uploaded to GitHub by accident. It doesn't remove a file that was already committed.

**2. What is the difference between a commit and a push?**
A commit saves a snapshot of my changes on my computer. A push uploads my commits to GitHub.

**3. Why does this repo use totals only for FRVD Running?**
People gave their details to FRVD Running, not to my portfolio. Totals let me show results without exposing any person.

## Step 1, session 2: Terminal practice

**1. What do `pwd`, `ls` and `cd` do?**
`pwd` shows which folder I'm in, `ls` lists what's inside it and `cd` moves me to another folder.

**2. What's the difference between `git add` and `git commit`?**
`git add` picks which changes go into the next snapshot. `git commit` saves that snapshot with a note.

**3. Why run `git status` before committing?**
It shows what is about to be saved, so I can catch stray or private files first. I committed an extra file by accident, then removed it in a second commit.
