# How Can We Help You

Workshop materials for the Office team (Licensing and FinOps).

> "You can find enjoyment in your work when you . . . eat and drink and find enjoyment for all your hard work. It is the gift of God."
> Ecclesiastes 3:13

We would like 90 minutes with one person from each department, to find out where our forms, approvals and licence queues are eating their week. Then we hand those hours back. This repository holds everything needed to propose that session and to run it.

Nothing here needs installing. Every file is a single page that opens in any browser.

---

## What is in here

| File | What it is | Who it is for |
|---|---|---|
| `index.html` | The start page. Opens each of the others in its own tab | Everybody. This is the link to share |
| `how-can-we-help-you-workshop-proposal.html` | The one-page proposal. The coffee question, the five HOW questions, the four boxes, and what we are asking for | Send this to the IT team lead to get the session approved |
| `workshop-board.html` | The live board. Editable boxes you type into during the session, with comments that sort themselves onto a wall | Open this on the projector while the session runs |
| `how-can-we-help-you-facilitator-pack.md` | The facilitator's pre-read. The reframed questions, 34 likely answers already sorted, the 90-minute run sheet, and the commitment tables | Read this before you run the session. Do not hand it out |

---

## Quick start

Open the start page. Everything else opens from there, each in its own tab, so you can leave the proposal open beside the board and switch between them.

**To show the proposal:** click **The proposal**. Press Ctrl+P (Cmd+P on a Mac) and choose "Save as PDF" if you want to send it by mail.

**To run a session:** click **The live board**, then **Present**, pick the department from the dropdown, and start typing.

---

## Running a session with the board

This replaces the whiteboard and the post-it notes. Everything the room says goes straight onto the screen, and the sorting happens as you go instead of at the end.

### 1. Before people arrive

- Open `workshop-board.html` on the projector machine.
- Click **Present**. The type gets bigger so it reads from the back of the room.
- Choose light or dark with the moon button, whichever suits the room.
- Pick the department from the **Department** dropdown. If it is not in the list, click **+** and add it.

### 2. During the session

There are six boxes on the screen. Five are questions we ask the department, and the sixth is the one we ask about ourselves.

- **Type into the big box** under each question as they talk. This is your running note.
- **Add a comment** using the row underneath: put a name in the first field, the comment in the second, then press Enter. Naming the person matters, because at the close you need volunteers rather than assignees.
- **Tag the comment** with the small dropdown next to it: Fix now, Build, Automate or Drop. The moment you tag it, it appears in the wall further down the page.

### 3. The wall

The four boxes at the bottom are the sort.

| Box | What belongs in it |
|---|---|
| **Fix now** | Blocking somebody or costing money today. Capped at five |
| **Build** | The structural fix, so Fix now stops refilling. Expect this to be the fullest box |
| **Automate** | Interrupt work that needs nobody's judgment. Most chasing lives here |
| **Drop** | Reports, forms and approval steps nobody uses |

The Fix now counter turns red when the room goes past five cards. That is not a bug, it is the moment to ask: **which of these comes off the wall to make room?**

Tick **show every department** to see everything collected so far, across all the sessions you have run. That is the view for the closing meeting.

### 4. At the end

- Click **PDF** to print the current department, cleanly, without the editing buttons.
- Click **Export** and keep the file. See the warning below.

---

## The buttons

| Button | What it does |
|---|---|
| **JW.ORG** at the far left | Back to the start page |
| **Department** dropdown | Switches between departments. Each one keeps its own answers, nothing bleeds across |
| **+** | Adds a department |
| **Rename** / **Delete** | Renames or removes the department you are on. Delete asks first if there is anything written under it |
| **Proposal** | Opens the one-pager in another tab, for when somebody asks what this session is for |
| **Present** | Makes everything about a third larger, for the projector. Click again for normal |
| **PDF** | Opens the print dialogue. Choose "Save as PDF". Editing controls are hidden automatically |
| **Export** | Downloads a backup file of everything, all departments |
| **Import** | Merges in a file somebody else exported |
| **Restore** | Shows the automatic snapshots and lets you go back to one |
| **Copy MD** | Copies the whole board as Markdown, ready to paste into a mail or a document |
| **Moon or sun** | Light or dark. It remembers your choice |

Under those buttons sit two small lines of status. The top one says **Saved** the moment your typing has been stored. The bottom one tracks the backup file: **never exported**, **changes not exported** in amber, or **exported 4 min ago** in green.

---

## Where your work is saved, and why it cannot vanish

Everything you type is saved in **the browser on that machine**. It is never sent anywhere, never committed to GitHub, and nothing a participant says is ever published. That is the right arrangement for a room full of candid answers, and there are four protections around it.

**It saves as you type.** Not on a button, not on closing the tab. Every keystroke and every comment lands within about a third of a second.

**Two tabs cannot overwrite each other.** Open the board twice, or on two windows side by side, and they keep each other in step. Every save merges rather than replaces, so a comment added in one tab can never wipe out a comment added in the other. Deleting is remembered as a deletion, so a removed comment does not come creeping back.

**It takes snapshots.** About once a minute the board photographs itself, and it keeps the last twelve. Click **Restore** to see them with times and counts. **Merge in** puts back anything missing without touching what is on the board now, so it cannot lose work. **Replace** goes back to that moment exactly and asks first.

**It tells you when you have not exported.** The status line turns amber the moment there are changes newer than your last export, and the browser asks for confirmation if you try to close the tab in that state.

With all that said, one habit still matters:

> **Click Export at the end of every session and keep the file.**

The snapshots live in the same browser as the notes. If somebody wipes the browser data, or the laptop is replaced, or you were in a private window, everything goes together. The exported file is the only copy that leaves the machine. Keep it the way you would keep a photograph of a whiteboard.

To bring one back, or to load it on another machine, click **Import** and choose the file. Importing only ever adds.

**Two things that catch people out.** A private or incognito window cannot save at all, and the board says so in a red bar across the top if that happens. And notes are tied to the exact address you opened, so a copy sitting on your own hard drive keeps a completely separate set from the published page. Pick one and stay with it.

---

## Collecting comments from other laptops

If people would rather type their own comments than have you type for them:

1. Send them the address of `workshop-board.html`.
2. They open it, pick their department, add their comments, and click **Export**.
3. They send you the file.
4. You click **Import** and choose it.

The merge adds their comments to yours, creates any department it does not recognise, and skips anything it has already got, so importing the same file twice is harmless.

What this does **not** do is let several people type into the same board at the same time and watch each other's words appear. That needs a server, and GitHub Pages only serves fixed files. For a session on a projector this has not mattered.

---

## Changing the questions

If you want to reword a question or add one, open `workshop-board.html` in any text editor and look for the block that starts:

```js
var QS=[
 {id:'q1',n:'How · 01',t:'How does something you need actually reach us, ...
```

- `t` is the question itself.
- `h` is the smaller grey line underneath it.
- Keep the `id` values as they are (`q1` to `q6`), otherwise notes already saved under those ids will not show up.

To change the departments that appear the first time somebody opens the page, edit the line beginning `var SEED=`. Departments added through the **+** button are not affected.

**Keep every question a "how" question.** That is not decoration. A how question asks for a mechanism, and a mechanism has steps, owners and durations attached to it. Nobody can answer "how does a request reach you" with "it is fine." What and why questions invite an opinion. How questions produce a map.

---

## Putting it on GitHub

### First time

1. Sign in at github.com, click **+** at the top right, then **New repository**.
2. Name it something like `office-workshop`, leave it **Public**, click **Create repository**.
3. On the empty repository page click **uploading an existing file**, drag all five files in, then **Commit changes**.
4. Go to the **Settings** tab, click **Pages** in the left sidebar. Under Source choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. Wait about a minute and refresh. GitHub shows the address.

Because `index.html` is in the repository, the plain address is the start page and everything opens from there:

```
https://YOUR-USERNAME.github.io/office-workshop/
```

That is the only link anybody needs. If you want to go straight to one page:

```
https://YOUR-USERNAME.github.io/office-workshop/workshop-board.html
https://YOUR-USERNAME.github.io/office-workshop/how-can-we-help-you-workshop-proposal.html
```

### Updating a file later

Open the file in the repository, click the pencil icon, make the change and commit. Or upload the newer version over the top of the old one. The published page catches up within a minute or two.

### If it has to stay private

GitHub Pages on a private repository needs a paid plan. The free alternative costs nothing and works identically: keep the files in a folder and open them by double-clicking. Every feature behaves the same offline, because there is nothing to fetch.

---

## Two things to fix before this goes out widely

- **The JW.ORG mark** in the page headers is set in ordinary type, not the official artwork. Replace it with the proper logo file from the internal brand resources.
- **Check the seeded department names** against how they are actually called here, and correct them.

---

## The spirit to run it in

From "Find Enjoyment in All Your Hard Work" (Life and Ministry Meeting Workbook, November 2016):

- **Cultivate a positive attitude.** We come asking, not auditing. Nobody is in trouble for a workaround they invented to get their assignment done.
- **Think about how your work helps others.** Every department exists so that another one can do its work, and that includes ours. Which is why we ask in both directions rather than running a complaints desk.
- **Do your best at work, then focus on family and worship.** The hours we hand back are not there to be refilled with more work.

The more the departments are actually connected, the better every one of them does. A team that gets very good at its own work while ignoring the ones either side of it has not removed effort, it has moved the effort next door, and it usually turns up as somebody's evening.

So the question runs both ways. We ask how we can help you, and we ask how you can help us, because the Office team goes home at the end of the day too.

> "as you look out not only for your own interests, but also for the interests of others."
> Philippians 2:4

---

*Scripture quotations are from the New World Translation of the Holy Scriptures.*
