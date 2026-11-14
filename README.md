# little kairos

![little kairos with a preview of its morning review queue.](assets/cover.jpg)

I built little kairos around a simple job-search habit. I wanted a short list I could read in the morning, with a clear reason each role was there and a draft I could make my own.

## From a job listing to a decision

1. **Set up a profile.** Add your CV or go through an interview-style setup. Confirm the experience and facts you want the app to use, then set your search preferences.
2. **Read the shortlist.** An overnight job scan collects new listings, merges duplicates and scores matches against your profile. Each score comes with reasons.
3. **Review the draft.** For stronger matches, the app prepares a CV, cover letter and email. A separate review step checks the draft and puts uncertain items aside for you.
4. **Decide what to send.** Open the application, read and edit the draft, then decide whether to use it.

## The morning queue

<img src="assets/queue.png" alt="Illustrative queue with three scored roles, a short cover-letter excerpt and review statuses." width="449">

This preview comes from the project’s own landing page and uses illustrative roles and draft text.

## How it was built

The app uses Next.js for the review screens, Supabase for profiles and application documents, and Trigger.dev for scheduled collection and drafting. I kept scoring separate from drafting so a match can be explained before any application is written.

[Visit little kairos](https://littlekairos.com) · [See the landing-page preview](assets/home.png) · [GitHub portfolio](https://github.com/brookewhatnall)
