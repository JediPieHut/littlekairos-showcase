# littleKairos

I wanted to know which jobs were worth a second look without reading the same advert on three different sites. The awkward bit was deciding what to keep when I had shortlisted a job on one site and skipped it on another.

[Open the job search](https://littlekairos.com/hunt.html) in your browser. The browser beta is free and needs no account. This repository contains the walkthrough and fictional examples. The app source is private.

![Two listings for a fictional video editor job. One was shortlisted and the other skipped. Both sources and both decisions are visible.](assets/decision.png)

## Try the same decision

Use a fresh browser profile so the examples stay out of your own list. [Download the two example files](https://github.com/JediPieHut/littlekairos-showcase/raw/refs/heads/main/assets/example-jobs.zip) and unzip them. The advert links in these files are fictional.

1. Open **Import / export** and select `example-synthetic.json`. Choose **Preview file**, then **Confirm import**. You should see six jobs.
2. Shortlist **Video Editor** and skip **Video Editor (m/w/d)**. Reload the page to check both decisions.
3. Import `example-synthetic-2.json` the same way. The update identifies the two listings as one job. You should have five jobs and one decision to make.
4. Select **Conflicts (1)** to see just the video editing job. Choose **Keep shortlisted** or **Keep skipped**. The full list comes back.
5. Open **History & linked listings** on that job. Both earlier decisions are still there, along with the one you kept.

## Use it for your own search

In **Discover**, load jobs from [Arbeitnow](https://www.arbeitnow.com/) or enter a company’s Greenhouse or Ashby board name. Choose **Save to jobs** to keep an advert. You can also use **Add job** to paste one from elsewhere.

In **Preferences**, add the experience you want to draw on. Check what the advert asks for against what you have done, edit your draft and set a follow-up date. You send the application yourself.

**Your list stays in this browser profile.** Anyone using the profile can read it. Before changing devices or clearing site data, download a workspace backup. The file is not encrypted. Restore it in an empty workspace. [How browser storage works](https://littlekairos.com/about#browser-data)

## How it works

I took the decision history from my CareerBeaver work and the review order from my job search tools. I set the rules for when to ask about a conflict. AI coding agents helped me build and test the JavaScript workspace and connect it to the Next.js app.

The browser requests listings directly from the board you choose. It can use priorities from an imported vacancy file to sort the list. The order is a guide to what to read first, not a prediction of who will interview you.

The [private beta](https://littlekairos.com/login) has a separate account queue for overnight searches. You can review a job from that queue in the browser or open a writing prompt in the beta assistant. The assistant receives the prompt only when you press **Send**. The two lists do not sync.

[More projects by Brooke Whatnall](https://jedipiehut.com/#projects)
