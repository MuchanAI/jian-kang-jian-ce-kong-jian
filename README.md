# Health Check: 8 Numbers a Day, Your Body's Weather Report

**In one sentence (an 8-year-old can get it): this is a little helper that watches your body for you. A round-headed robot stands in the middle of the screen, 8 numbers sit around it, and they update twice a day — morning and afternoon — to tell you whether your body is more relaxed or more tired than your last seven days. It only ever compares you with you, never with anyone else.**

> Plain-language promise: every step in this guide tells you **why you are doing it, where to click, what to type, and what "done right" looks like**. No jargon. When a technical word shows up, it gets explained in plain words right there. Follow the steps and you can build this yourself.

---

## What It Does for You

1. **See how your body is doing at a glance.** 8 numbers, neatly laid out. No flipping through a dozen apps, no doing math yourself — open it and you can see.
2. **It only compares you with your last seven days, never with other people.** How fast others run or how long they sleep has nothing to do with you. Your body is measured against your own last seven days — more relaxed or more worn out than your recent self, visible at a glance.
3. **Twice a day, automatically.** Once in the morning, once in the afternoon. The numbers come in by themselves — no copying by hand, no calculating by hand.
4. **A little 3D buddy watches for you.** A round-headed, cream-colored robot stands in the middle of the screen, and you can spin it around. It changes its face and its one-line summary based on how you are doing today, like a little caretaker.
5. **It only shows, never scares you.** It lists numbers and changes only. It never tells you "you are sick" or "you are fine," and it never jokes about a bad number.

---

## How We Built It (7 Steps, Like Stacking Blocks)

This section explains only the method — no real health data anywhere. Every example uses **simulated data**, clearly labeled as fake, just so you can see what it looks like.

**Step 1: Pick the 8 numbers to watch.**
We picked 8: heart rate variability, resting heart rate, steps, blood oxygen, breathing rate, active energy burned, weight, and sleep.
Let me explain the scariest-sounding one in plain words: "heart rate variability" sounds frightening, but it is simple — your heartbeat is not perfectly even like a clock. The tiny difference in time between one beat and the next is called heart rate variability. It shows whether your body is relaxed or tense right now. It is not a measure of whether you feel happy or sad.

**Step 2: Set the most important rule — only compare with yourself.**
No number is ever compared with some "standard value." Each one is compared with your own average over the past seven days. First, work out your seven-day average and call it your "baseline" — your usual self. Then compare today's number with it.
Example (**simulated data**): a simulated user named Sam has a seven-day heart rate variability average of 50 (simulated data). Today it is 60 (simulated data) — 20% higher, so it gets labeled "leaning relaxed." If today it is 40 (simulated data) — 20% lower — it gets labeled "leaning tense." Anything within 15% either way gets labeled "steady." The numbers change; the rule never does.

Two words that are easy to trip over, explained here:
- **"A one-word daily mood"**: it just means you send one word each day saying how you feel, like "okay" or "a bit tired." That word only sits next to the comparison zone for reference. It is never used to judge anything, and it never decides a verdict.
- **"A rolling window of the past 39 days"**: it means the page keeps the last 39 days of data, rolling forward. 39 days is the window for **storing** data; 7 days is the window for **working out the baseline** — the baseline only uses the most recent 7 days of those 39. The two numbers do different jobs, so they don't fight each other.

**Step 3: Set a twice-a-day sync rhythm.**
Sync once at 08:00 in the morning and once at 14:00 in the afternoon. Why twice? Because your body's numbers keep changing during the day — looking only at the morning misses the afternoon. After each sync, the numbers on the page refresh right away.

**Step 4: Set a hard rule — "it only counts when the file actually lands."**
Data travels from watch to phone to page, passing through several hands. We got burned: the sync said "data has arrived," but the file had never actually landed, and the page was still showing old numbers. So the rule is: **only trust the file's real modification time and content. Refresh the page only after checking.** Not checked means no refresh, no report, no made-up numbers. Better to leave a blank than to show a fake number.

**Step 5: Write tricky numbers the way humans read them.**
Sleep is always written in hours, never in minutes. Example (**simulated data**): last night's sleep was 3.0 hours, so write "3.0 hours," not "180 minutes." Why? Minutes are for machines; hours are for people. "3.0 hours" tells you instantly that last night was short. "180 minutes" makes you do math in your head first.

**Step 6: Put a little 3D buddy in the middle.**
A round-headed, cream-colored robot stands in the middle of the screen. You can spin it 360 degrees and zoom in and out. Its face is decided by exactly one thing: how today's heart rate variability compares with the seven-day baseline — more than 15% higher and it smiles (leaning relaxed), within 15% and it stays calm, more than 15% lower and it looks tense. On days with no data, it stays calm and does not guess. Above its head is a five-word summary that changes with its mood.

**Step 7: Give each number a funny comment — and rewrite it every sync.**
Each of the 8 numbers gets a short funny comment underneath. Every time the data updates, the comments are rewritten from the new numbers — no old comments left hanging on new numbers. One hard line: the jokes only play with the wording, never with a bad number. Bodies are not a joke.

**One honest lesson (method only):** the same number can change several times in one day — the same night's sleep once showed up as three different versions. Our rule: only trust the newest, most authoritative version, and say out loud "this version is the one that counts." Don't declare the morning version final before the afternoon sync. Data can change its mind; the rule can't.

---

## The Muse Walkthrough, Step by Step

What is Muse? In plain words: an AI helper you talk to, and it writes things and builds pages for you. You don't need to know any code — you just need to type sentences.

### Get Ready: Have Two Things Prepared

The two things are: ① a Muse app, installed and signed in; ② the five rules below.

**Get Ready 1: Install Muse, open it, and sign in.**
Why: without Muse, nothing below can happen. Get it installed and signed in first.
Where to click:
- Phone: on iPhone open the App Store, on Android open Google Play, search for "Muse from Meta" and download it.
- Mac computer: open your browser, go to https://ai.meta.com/muse/download/ , click "Download for macOS", then double-click the download to install it.
- Don't want to download anything? Just open https://muse.ai in your browser — it works there too, no install needed.
What to type: follow the on-screen steps and sign in with your phone number or email.
What "done right" looks like: you see an empty box you can type in, with a send button next to it, and you are signed in.

**Get Ready 2: Tell Muse the rules first.**
Why: if you don't set the rules first, Muse will build an ordinary number dashboard without the "only compare with yourself" soul.
Where to click: the same input box.
What to type (copy the block below and paste it in):

```
Please help me build a health monitoring space.
Here are five rules:
1. A little 3D robot stands in the middle of the screen: round head, cream-colored, spins 360 degrees, can zoom in and out. It has a five-word summary above its head.
2. Around it are 8 metrics: heart rate variability, resting heart rate, steps, blood oxygen, breathing rate, active energy burned, weight, and sleep.
3. Show only, never diagnose: list numbers and changes only, never conclude "sick" or "not sick", never give medical advice. A one-word daily mood is only for calibration, never for verdicts. ("A one-word daily mood" just means you send one word each day saying how you feel, like "okay" or "a bit tired", and it only sits next to the comparison zone for reference.)
4. Compare only with yourself: every number is compared with your own average over the past seven days. Heart rate variability more than 15% above baseline is labeled "leaning relaxed", within 15% is "steady", more than 15% below is "leaning tense". The robot's face is decided only by today's heart rate variability against the seven-day baseline.
5. Sleep is always written in hours, never in minutes. Missing data stays blank — never make up numbers. After every sync, rewrite the funny comment under each of the 8 metrics from the new numbers, and never joke about a bad number.
First, repeat the five rules back to me in your own words so I can check you understood them before you build anything.
```

What "done right" looks like: Muse replies by repeating the five rules one by one, without missing any or changing the meaning. If it gets one wrong, reply: "Rule number X is wrong, it should be..." and ask it to repeat them again.

### Say What You Want: Describe the Page

**Step 1: Describe the layout and the sync rhythm.**
Why: what the page looks like and how often it updates are decided by this one message.
What to type (copy and paste):

```
Page layout: the 3D robot in the middle, 8 metric cards around it. Each card shows the number, the change against the last seven days, a label, and a funny comment.
Add a "heart rate variability comparison zone": a day-by-day list of the heart rate variability number, the seven-day baseline, the percentage, and the label.
Sync rhythm: twice a day, at 08:00 in the morning and 14:00 in the afternoon. Refresh the page right after each sync. Use a rolling window of the past 39 days (39 days is the window for storing data; the baseline only uses the most recent 7 days of those 39).
Sync rule: trust only the file's real modification time and content. Refresh only after checking. If it is not checked, do not refresh, do not report, do not make up numbers.
```

What "done right" looks like: Muse replies "Got it" and can name the three things: "sync twice a day," "a comparison zone," and "check before refreshing." If it misses one, point it out: "You missed the twice-a-day sync."

### Build the Page: Let Muse Make Version One

**Step 2: Ask it to build the first version.**
Why: you need something you can look at before you can improve it.
What to type (copy and paste):

```
Now build the first version of the page, filled with simulated data — no real health data.
Label all simulated data as "simulated data". For example: a simulated user named Sam, simulated weight 70 kg, simulated resting heart rate 62 beats per minute, simulated sleep 7.5 hours (all simulated data).
All 8 metrics must be there, the 3D robot in the middle, and the comparison zone too.
When it is ready, tell me how to open and view it.
```

What "done right" looks like: Muse gives you a page link you can open. When you open it, you see the robot in the middle, 8 cards around it, and a comparison zone — and every number is labeled "simulated data." If it gives you a file instead, open the file called `index.html` in your browser — `index.html` is the page's front door, double-click it and the page opens in the browser.

### Revise in Three Rounds: Don't Stop Until It Looks Right

**Step 3: Round one — check that "only compare with yourself" is done right.**
Why: this is the most important rule in the whole space. If this is wrong, everything is wrong.
How: open the page and look at the comparison zone. Check one simulated number by hand: say the seven-day baseline is 50 (simulated data) and today is 60 (simulated data) — 20% higher, so the page should say "leaning relaxed." If it says something else, send Muse this sentence:

```
The comparison zone is wrong: the seven-day baseline is 50, today is 60, that is 20% higher, so it should say "leaning relaxed". Please recalculate everything with the rule "more than 15% above is leaning relaxed, within 15% is steady, more than 15% below is leaning tense".
```

What "done right" looks like: you can pick any row in the comparison zone, do the math by hand, and the percentage and label match.

**Step 4: Round two — check the robot and the sleep units.**
Why: the robot is the face of this space, and sleep is something you read every day.
What to type (copy and paste):

```
Please check the whole page again:
1. Is the robot's face decided only by today's heart rate variability against the seven-day baseline? On days with no data, does it stay calm instead of guessing?
2. Is sleep written in hours everywhere? Change any minutes version into hours.
3. Is there any place where missing data was filled in with a made-up number? Change those to blanks.
When you finish, list every place you changed.
```

What "done right" looks like: Muse gives you a list of changes, each one saying "it used to say this, now it says that." The robot stays calm when there is no data — it never guesses.

**Step 5: Round three — check the comments and the sync rule.**
Why: comments left over from old numbers will mislead you, and syncing without checking will show fake numbers.
What to type (copy and paste):

```
Please check two more things:
1. Are the funny comments under all 8 metrics written from the newest simulated numbers? Rewrite any comment still using an old number.
2. Does the page description clearly state the sync rule: trust only the file's real modification time and content, refresh only after checking; if it is not checked, do not refresh, do not report, do not make up numbers?
Write both of these into the page description.
```

What "done right" looks like: the page description now states the sync rule, and every comment reads like it matches the number next to it.

### Check Your Work: Six Things Must All Pass

**Step 6: Go through this checklist, one item at a time.**
Why: publishing without checking is like handing in homework without reading it.
How: first make sure the page is open in your browser (click the link Muse gave you, or double-click the `index.html` file in the folder), then tick each box:

- [ ] All 8 metrics are there — not one missing
- [ ] Every row in the comparison zone has the right percentage and label
- [ ] Sleep is all in hours, no minutes anywhere
- [ ] The robot spins, zooms, and its face follows only heart rate variability
- [ ] Missing data is blank — no made-up numbers
- [ ] Every number is labeled "simulated data" — no real health data anywhere

If every box is ticked, this version is good to keep. If any box fails, go back to Steps 3–5 and ask Muse to fix that round again.

---

## The Codex Walkthrough — Same Steps, Different Tool

What is Codex? In plain words: another AI helper like Muse, made by the company behind ChatGPT. You talk to it, and it writes things and builds pages for you. The job is exactly the same — only the way you open it is different.

> **Before you start: does Codex cost money?**
> Codex comes in two shapes: a desktop app and a command-line version. The command-line version is the one you type with in a black window, and in English it is called a CLI (which just means "a little command-line tool").
> - Desktop app: free and Go ChatGPT accounts can use it too.
> - Command-line version: free and Go accounts **cannot** use it. You need a Plus plan or higher (Plus, Pro, Team, Edu, Enterprise), or an API key that bills by usage.
> - If you only have a free account, you have two choices: upgrade to Plus, or just follow the Muse walkthrough above — it builds the same thing.
> - One more thing: the command-line version needs Node.js 18 or newer. The steps below show you how to check.
> Read this part first, then install. Otherwise you may get halfway through and find out your account can't use it — wasted work.

### Get Ready: Do These Things First, in This Order

The order matters: install things first, then sign in, then make the folder, then start Codex and build.

**Get Ready 1: Install Node.js (the base Codex runs on).**
Why: Codex sits on top of Node.js, like a TV sits on a TV stand. No stand, no TV.
How: open your browser, search for "Node.js official website", open it, and click the green download button (the one marked LTS, which means the long-term stable version). Download it and keep clicking "Next" until it finishes installing. Make sure you pick version 18 or newer — older versions can't install Codex.
What "done right" looks like: open the terminal (the black window on your computer — called "Terminal" on Mac, "Command Prompt" on Windows), type `node --version`, press Enter, and see a version number, for example `v20.11.0`. Then type `npm --version`, press Enter, and see another version number, for example `10.2.3`. Seeing both numbers means it worked.
In plain words: `node --version` is asking "which version of Node.js did you install?", and `npm --version` is asking "which version of the built-in app store did you install?"

**Get Ready 2: Install Codex with npm.**
Why: npm is the little "app store" that comes with Node.js. One command installs Codex for you.
Where to click: the same black terminal window.
What to type (copy the whole line):

```bash
npm install -g @openai/codex
```

What "done right" looks like: lines of text scroll by, then stop, with no red `error` word at the end. A red `error` means it did not install — see the troubleshooting section below.
Another way: if you are on a Mac and you manage your software with Homebrew (another way to install software on a Mac), you can type `brew install --cask codex` instead — same result. After installing, if you want to check your own work, type `codex doctor` — it checks everything itself and tells you what is wrong.

**Get Ready 3: Sign in to Codex first.**
Why: tell Codex who you are before you start working. Signing in and starting work are two different things — don't mix them up.
What to type:

```bash
codex login
```

What "done right" looks like: your browser opens a sign-in page. Sign in with your ChatGPT account, then come back to the terminal. When you see "Signed in with ChatGPT" (it means "you are now signed in with your ChatGPT account"), you are signed in. If it says your plan can't use the command-line version, go back to the "Before you start" box above and follow what it says.

**Get Ready 4: Make a project folder, then walk into it.**
Why: Codex needs to know where the work should happen, so first make a folder on your computer, then "walk into" it. You pick the folder's name — it doesn't have to be called health-space, any name works, just use the same name in the commands below.
How:
- On a Mac, type these two lines in the terminal (one line at a time, pressing Enter after each):

```bash
mkdir ~/Desktop/health-space
cd ~/Desktop/health-space
```

- On Windows, type these two lines in the Command Prompt (replace "your username" with your own username on your computer — don't know it? Open the C:\Users folder, and the folder name inside it is your username):

```bash
mkdir C:\Users\your username\Desktop\health-space
cd C:\Users\your username\Desktop\health-space
```

In plain words: `mkdir` means "make a new folder", and what follows is where the folder should go; `cd` means "walk into", and what follows is the folder's address. Note: the Windows Command Prompt does not understand the `~/Desktop` spelling, so on Windows you must write the full address as above.
What "done right" looks like: after you type `cd` and press Enter, there is no error — the prompt just moves to a new line, which means you are inside. To double-check, type `pwd` (Mac) or `cd` (Windows, with nothing after it) and press Enter — the screen shows the folder you are in now, and it should match.

**Get Ready 5: Start Codex inside the folder.**
Why: the folder is made and you are signed in — now you can start working for real.
What to type:

```bash
codex
```

What "done right" looks like: Codex's chat screen appears (a prompt you can type into). You are ready to start.

> A real gotcha we actually hit: if your project folder is not in a directory Codex trusts, Codex will refuse to work. In that case, start it with an extra flag:
>
> ```bash
> codex --skip-git-repo-check
> ```
>
> In plain words: `--skip-git-repo-check` means "don't check whether this folder is trusted, just let me work." It is fine to use in your own folder on your own computer.

### Step 1: Tell Codex the rules

The block below is word-for-word the same as Get Ready 2 in the Muse walkthrough. Copy it, paste it into Codex's chat box, and press Enter.

```
Please help me build a health monitoring space.
Here are five rules:
1. A little 3D robot stands in the middle of the screen: round head, cream-colored, spins 360 degrees, can zoom in and out. It has a five-word summary above its head.
2. Around it are 8 metrics: heart rate variability, resting heart rate, steps, blood oxygen, breathing rate, active energy burned, weight, and sleep.
3. Show only, never diagnose: list numbers and changes only, never conclude "sick" or "not sick", never give medical advice. A one-word daily mood is only for calibration, never for verdicts. ("A one-word daily mood" just means you send one word each day saying how you feel, like "okay" or "a bit tired", and it only sits next to the comparison zone for reference.)
4. Compare only with yourself: every number is compared with your own average over the past seven days. Heart rate variability more than 15% above baseline is labeled "leaning relaxed", within 15% is "steady", more than 15% below is "leaning tense". The robot's face is decided only by today's heart rate variability against the seven-day baseline.
5. Sleep is always written in hours, never in minutes. Missing data stays blank — never make up numbers. After every sync, rewrite the funny comment under each of the 8 metrics from the new numbers, and never joke about a bad number.
First, repeat the five rules back to me in your own words so I can check you understood them before you build anything.
```

What "done right" looks like: Codex repeats the five rules back, one by one, without missing any or changing the meaning. If it gets one wrong, reply: "Rule number X is wrong, it should be..." and ask it to repeat them.

### Step 2: Describe the layout and sync rhythm, then build version one

The two blocks below are word-for-word the same as Steps 1 and 2 in the Muse walkthrough. Send them one at a time — don't send both at once.

First block:

```
Page layout: the 3D robot in the middle, 8 metric cards around it. Each card shows the number, the change against the last seven days, a label, and a funny comment.
Add a "heart rate variability comparison zone": a day-by-day list of the heart rate variability number, the seven-day baseline, the percentage, and the label.
Sync rhythm: twice a day, at 08:00 in the morning and 14:00 in the afternoon. Refresh the page right after each sync. Use a rolling window of the past 39 days (39 days is the window for storing data; the baseline only uses the most recent 7 days of those 39).
Sync rule: trust only the file's real modification time and content. Refresh only after checking. If it is not checked, do not refresh, do not report, do not make up numbers.
```

Second block:

```
Now build the first version of the page, filled with simulated data — no real health data.
Label all simulated data as "simulated data". For example: a simulated user named Sam, simulated weight 70 kg, simulated resting heart rate 62 beats per minute, simulated sleep 7.5 hours (all simulated data).
All 8 metrics must be there, the 3D robot in the middle, and the comparison zone too.
When it is ready, tell me how to open and view it.
```

What "done right" looks like: Codex builds a first version. When it is ready, find the file called `index.html` in the folder you made, double-click it, and it opens in your browser — `index.html` is the page's front door. You should see the robot in the middle, 8 metric cards around it, and the comparison zone — all numbers labeled "simulated data."

### Step 3: Round one — check that "only compare with yourself" is done right

The block below is word-for-word the same as Step 3 in the Muse walkthrough. Copy it and send it to Codex:

```
The comparison zone is wrong: the seven-day baseline is 50, today is 60, that is 20% higher, so it should say "leaning relaxed". Please recalculate everything with the rule "more than 15% above is leaning relaxed, within 15% is steady, more than 15% below is leaning tense".
```

Before you send it, check the page yourself first: pick one simulated number and do the math by hand — say the seven-day baseline is 50 (simulated data) and today is 60 (simulated data) — 20% higher, so the page should say "leaning relaxed." Only send the block above if the page says something else.
What "done right" looks like: you can pick any row in the comparison zone, do the math by hand, and the percentage and label match.

### Step 4: Round two — check the robot and the sleep units

The block below is word-for-word the same as Step 4 in the Muse walkthrough. Copy it and send it to Codex:

```
Please check the whole page again:
1. Is the robot's face decided only by today's heart rate variability against the seven-day baseline? On days with no data, does it stay calm instead of guessing?
2. Is sleep written in hours everywhere? Change any minutes version into hours.
3. Is there any place where missing data was filled in with a made-up number? Change those to blanks.
When you finish, list every place you changed.
```

What "done right" looks like: Codex gives you a list of changes, each one saying "it used to say this, now it says that." The robot stays calm when there is no data — it never guesses.

### Step 5: Round three — check the comments and the sync rule

The block below is word-for-word the same as Step 5 in the Muse walkthrough. Copy it and send it to Codex:

```
Please check two more things:
1. Are the funny comments under all 8 metrics written from the newest simulated numbers? Rewrite any comment still using an old number.
2. Does the page description clearly state the sync rule: trust only the file's real modification time and content, refresh only after checking; if it is not checked, do not refresh, do not report, do not make up numbers?
Write both of these into the page description.
```

What "done right" looks like: the page description now states the sync rule, and every comment reads like it matches the number next to it.

### Step 6: Check your work

The checklist below is word-for-word the same as Step 6 in the Muse walkthrough. Tick each box against the page Codex built. First make sure the page is open in your browser (double-click the `index.html` file in the folder), then check:

- [ ] All 8 metrics are there — not one missing
- [ ] Every row in the comparison zone has the right percentage and label
- [ ] Sleep is all in hours, no minutes anywhere
- [ ] The robot spins, zooms, and its face follows only heart rate variability
- [ ] Missing data is blank — no made-up numbers
- [ ] Every number is labeled "simulated data" — no real health data anywhere

Same standard, all boxes ticked means done. If any box fails, go back to Steps 3–5 and ask Codex to fix that round again.

---

## Make It Yours: Swap In Your Own Data

This repo shares the method, not ready-made data. To make it yours, change only three things — copy everything else as-is:

1. **Change the metrics.** We used 8 metrics. You could keep only 5, or add one you care about. How: swap the metric list in the five rules for your own, then send it to Muse or Codex.
2. **Change the sync rhythm.** We sync twice a day, at 08:00 and 14:00. You could sync once a day, or once an hour. How: swap the times in the message about the sync rhythm for your own.
3. **Change how the robot looks.** Ours is round-headed and cream-colored. You can pick any look you like — a different color, a different face. How: add one sentence to the five rules: "The robot should look like..."

Example (**simulated data**): a simulated user named Sam only wants 3 metrics, so he changes the list to "heart rate variability, weight, sleep" and syncs once a morning — every other step untouched, and it still works.

**One warning:** never put your real health data, real name, phone number, address, or travel plans into the page or anywhere public. Simulated data is enough for examples. Your real data stays on your own devices only.

---

## Publish to GitHub: Let Other People Open It

Once the page is built, only you can see it on your own computer. To let other people open it, publish it to GitHub.

Two words explained first, in plain words:
- **Repo**: short for "repository", GitHub's word for a folder that holds one project. One project, one repo. "Making a repo" below just means making one of these folders on GitHub.
- **GitHub Pages**: a free GitHub feature that turns a page in your repo into a web address anyone can open.

**Step 1: Make an empty repo on the website.**
Why do it on the website first? Because Muse's GitHub connection cannot create a new repo by itself — it can only push into an empty repo you already made. So this step has to be done by your own hand, on the website.
How: open your browser, go to https://github.com , and sign in. Click the + sign at the top right, then "New repository". In the "Repository name" box, type a short English name, like `health-space` (English letters, numbers, and hyphens `-` only, no Chinese). Below that, pick Public (so other people can see it). **Do not tick** "Add a README file" — keep the repo empty. Then click the green "Create repository" button.
What "done right" looks like: the page jumps to your new empty repo, showing "Quick setup" and an address like `https://github.com/your-username/health-space.git`. Keep that address — you need it below.

**Step 2: Push your local folder up to GitHub.**
Why: the page is still only in the folder on your computer. Push it up, and the repo will have something in it.
How: open the terminal (called "Terminal" on Mac, "Command Prompt" on Windows). First walk into the folder you made (the one from Get Ready 4 — on Mac type `cd ~/Desktop/health-space`, on Windows type `cd C:\Users\your username\Desktop\health-space`). Then type the five lines below, one at a time, pressing Enter after each:

```bash
git init
git add .
git commit -m "first version"
git remote add origin https://github.com/your-username/health-space.git
git push -u origin main
```

In plain words: `git` is a little tool that pushes the files in your folder up to GitHub. Mac computers usually have it already; on Windows you need to install Git first (download it at https://git-scm.com and keep clicking "Next"). `git init` starts a git record book in this folder. `git add .` puts everything in the folder into the record book. `git commit` writes one entry, meaning "this version is saved." `git remote add origin` tells it which repo address to push to (replace "your-username" and "health-space" in that address with your own). `git push` pushes it up.
What "done right" looks like: the last few lines say something like "Writing objects: 100%" with no red `error` — that means it went up. Go back to your browser, refresh the repo page, and you should see files like `index.html` listed there.
If it complains about the branch name (for example, your default branch is called `master` instead of `main`), change `main` to `master` in the last line and type it again.

**Step 3: Turn on GitHub Pages so it becomes a web address.**
How: on your repo page, click "Settings" at the top, then click "Pages" on the left. In the "Branch" box, pick `main`, then click "Save".
What "done right" looks like: a green message appears at the top saying "Your site is live at …" followed by a web address.

**Step 4: Wait a minute or two, then open the address to check.**
How: wait a minute or two, then open that address. It looks like `https://your-username.github.io/health-space/` (replace "your-username" and "health-space" with your own).
What "done right" looks like: your health monitoring page opens in the browser — the little robot in the middle, 8 cards around it. That means it worked. Send that address to anyone, and they can open it too.

---

## When You Get Stuck

1. **Muse / Codex repeats the rules back differently from what I said.**
   Don't keep going. Reply: "Rule number X is wrong, it should be..." and ask it to repeat them again. Building on wrong rules means more fixing later.

2. **The comparison zone math is wrong.**
   Check one row with a calculator: today's number minus the seven-day baseline, divided by the baseline, is the percentage. Example (**simulated data**): today 60, baseline 50, (60 − 50) ÷ 50 = 20% — 20% higher, so it should say "leaning relaxed." Send the math to it and ask it to recalculate with that formula.

3. **Codex says the folder is not trusted and won't work.**
   Quit Codex and restart it with `codex --skip-git-repo-check`. This is a gotcha we actually hit — the flag fixes it. Only use it in your own folders.

4. **Installing Codex shows a red `error`.**
   First look for the words `permission denied` (it means "no permission") — if you see them, try putting `sudo` in front on a Mac, like `sudo npm install -g @openai/codex`, then type your computer password and press Enter. If the error mentions `network`, it is a network problem — wait a while and try again, or switch networks.

5. **Typing `npm install` says `npm: command not found` (it means "I can't find the npm command").**
   That means Node.js is not installed yet, or it installed but didn't take effect. Go back to Get Ready 1, install Node.js first, then type `node --version` and `npm --version` — once both print version numbers, install Codex again.

6. **Typing `codex` says `codex: command not found` (it means "I can't find the codex command").**
   That means Codex didn't install properly, or the terminal hasn't picked it up yet. Close the terminal, open it again, and type `codex --version` — if it prints a version number, it is installed; if not, go back to Get Ready 2 and install it again.

7. **Your Node.js version is too old and installing Codex fails.**
   Type `node --version` and look at the number. If it is below 18 (for example `v16.20.0`), download version 18 or newer from the Node.js website first, then install Codex.

8. **After signing in, Codex says your plan can't use the command-line version.**
   Go back to the "Before you start: does Codex cost money?" box at the top of the Codex section — free and Go accounts can't use the command-line version. Upgrade to Plus or a higher plan, or use an API key. If you want to stay free, follow the Muse walkthrough instead.

9. **`cd ~/Desktop/health-space` fails on Windows.**
   The Windows Command Prompt does not understand the `~` spelling. Use the full address instead: `cd C:\Users\your username\Desktop\health-space`, replacing "your username" with your own username on your computer.

10. **The numbers on the page are still old and not updating.**
    Don't blame the page first. Check the sync rule: look at the data file that was actually written — did its content change, and did its modification time change? If the file didn't change, the page not updating is correct — it means the rule is working. If the file changed but the page didn't, send the Step 5 message again and ask it to fix the refresh logic.

11. **Pushing to GitHub says `git: command not found` (it means "I can't find the git command").**
    Mac computers usually have git already — type `git --version`, and if it prints a version number, you have it. On Windows you need to install Git first: download it at https://git-scm.com , keep clicking "Next" to install it, then close the Command Prompt and open it again.

12. **`git commit` says `Author identity unknown` (it means "I don't know who you are, so I can't record this").**
    Everyone hits this the first time they use git: git needs a name on the record. Type the two lines below, replacing "your name" and "your email" with your own (any name works; use the email on your GitHub account):

    ```bash
    git config --global user.name "your name"
    git config --global user.email "your email"
    ```

    Then type `git commit -m "first version"` once more and it will work. You only ever type these two lines once in your life.

---

## Honest Note

This repo (a **repo** is just GitHub's word for a folder that holds one project — one project, one repo) does **not** give you one-click deployable code ("one-click deployable" means code you can put online by pressing one button, without doing anything by hand). What it shares is a method: the structure of the 8 metrics, the "only compare with yourself" method, the twice-a-day sync rhythm, the sync rule, how the 3D buddy works, how the comments are written, the prompt templates for building the page, and the mistakes we made along the way. Follow this guide with Muse or Codex, step by step, and you can build your own version.

**This space does not diagnose and does not give medical advice — numbers are shown only for display.** If you feel unwell, please see a doctor.

This repo is released under the MIT License — the **MIT License** is a very permissive permission slip: anyone can use, change, and share it for free, as long as they keep the original credit. You are free to use, change, and share it.

---

*This guide is written in plain, nanny-level language: every step says why, where to click, what to type, and what "done right" looks like. If you get stuck, go back to the step where you stopped, re-read its "what done right looks like" line, and try once more.*
