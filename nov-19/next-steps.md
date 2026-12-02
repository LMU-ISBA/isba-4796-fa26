# Capstone next steps after Thanksgiving

Updated Wed Dec 2, 2026. For every capstone team, ISBA 4796 and ISBA 3720.

Welcome back. You have two weeks left in the term, and most stakeholders are
busy in December. So the plan changes in two ways. Your first stakeholder
meeting can happen in January, but you prepare for it now and show that you
reached out. And you no longer need to wait for your advisor's go-ahead to send
the email.

## Dates

- Mon Dec 7, 11:59 PM: send your stakeholder email.
- Thu Dec 10, 11:59 PM: push everything to `main` on GitHub.

You don't have to push before Dec 10, but commit and push each time you finish
something. Your advisor reads `main`, and work that isn't there isn't handed in.

## What's due on Dec 10

- Your PRD, filled in as far as you can take it. Sections 1 to 5 each end with
  a "To confirm:" line. Section 6 lists every one of those items, ranked.
- A meeting folder for your first stakeholder meeting, with an agenda, a record
  of your email, and a screenshot of the sent message.
- Your stakeholder's written confirmation, if you met before Dec 10. If you
  didn't, a note that the meeting moved to January.
- `TASKS.md` with every task in the right section.

The Thu Dec 3 stand-up and the recorded presentation are dropped. If you
already committed a stand-up or made a recording, keep it. Your team presents
in January instead, after your first stakeholder meeting.

## Who you email

Email the first contact on the roster, whoever that is. If your first contact
is a professor, email that professor to set up your kickoff, and the professor
decides when the stakeholder joins. If your first contact is a teammate, that
teammate emails their manager. The two baseball teams share a first contact,
so they send one joint email to Brad Haskell. If you're working alone, you
email your manager or stakeholder. This replaces the line in
`stakeholder/email.md` that says to skip the email.

Copy your advisor. Send it unless your advisor has told you to hold. If your
advisor says hold, save that message in `outreach.md` and you're done with the
email.

## The meeting folder

Your repository gets a new folder, `meetings/`, with one folder per meeting.
In the spring this becomes part of your project wiki, so it holds the agenda,
your notes, any transcript or summary, and screenshots.

```text
meetings/
  README.md                       one line per meeting
  tbd-stakeholder-kickoff/
    agenda.md
    outreach.md
    media/
      outreach-sent.png
```

The folder starts with `tbd-` because you don't have a date yet. On the day of
the meeting, rename it to the date, like `2026-12-08-stakeholder-kickoff`. Ask
Claude Code to do the rename with `git mv`.

For the screenshot, open the sent message in its own view. The To, Cc, date,
and body should show. Crop out your inbox list and any other email.

Don't commit a transcript or a screenshot with your stakeholder's internal
information until your stakeholder agrees to the repository.

## Update your TASKS.md and README.md

One driver per team does this. Everyone else pulls afterward. If you're
working alone, you're the driver.

1. Open your team's repository in Claude Code.
2. Copy the prompt below.
3. Paste it into Claude Code.
4. Read the changes Claude Code shows you.
5. Tell Claude Code to commit and push.
6. Tell your teammates to pull.

```text
Update TASKS.md and README.md in this repository. Pull first. Keep the format
of each file.

1. Replace TASK-3 with "TASK-3: Fill in the PRD for the stakeholder meeting."
   Due: Thu Dec 10, 11:59 PM. Acceptance items:
   - Each claim in PRD.md is marked confirmed or assumed.
   - Sections 1 to 5 of PRD.md each end with a "To confirm:" line that names
     what we don't know yet.
   - Section 6 lists every "To confirm:" item, one row each, ranked with the
     most important first.
   - PRD.md is committed and pushed to main.

2. Replace TASK-4 with "TASK-4: Send the stakeholder email."
   Due: Mon Dec 7, 11:59 PM. Acceptance items:
   - The email goes to the first contact on the roster. If that's a professor,
     the email asks the professor to set up our kickoff. If that's a teammate,
     the teammate emails their manager. If another team shares our first
     contact, both teams send one joint email.
   - The email is drafted from stakeholder/email.md and offers three times.
   - Our advisor is copied.
   - The email is sent, unless our advisor told us to hold.
   - meetings/tbd-stakeholder-kickoff/outreach.md records the send date, the
     recipient's name and role, who was copied, the email text, and each reply.
   - meetings/tbd-stakeholder-kickoff/media/outreach-sent.png shows the sent
     message only, with the inbox list cropped out.
   - If our advisor said hold, outreach.md has that message instead.

3. Replace TASK-5 with "TASK-5: Dropped. No action needed." Move it to Done.

4. Replace TASK-6 with "TASK-6: Prepare for the stakeholder meeting."
   Due: Thu Dec 10, 11:59 PM. Acceptance items:
   - meetings/tbd-stakeholder-kickoff/agenda.md has the goal of the meeting,
     who leads, who takes notes, the top three questions from section 6 of
     PRD.md, and the "Cover these before you leave" items from
     stakeholder/interview-guide.md.
   - meetings/README.md lists each meeting with its date or "not yet
     scheduled," who it's with, its purpose, and a one-line outcome.
   - If the meeting happens, the folder is renamed to its date with git mv.
   - If the meeting happens, notes.md in the folder is filled in the same day
     from stakeholder/interview-notes-template.md.

5. Replace TASK-7 with "TASK-7: Get written confirmation, or record the move
   to January." Due: Thu Dec 10, 11:59 PM. Acceptance items:
   - If we met before Dec 10: our team agrees on the wording, the note in
     stakeholder/confirmation.md is sent with our advisor copied, and the
     reply is saved in the meeting folder, or PRD.md is marked unconfirmed.
   - If we didn't meet before Dec 10: outreach.md says "Moved to January"
     with the date we expect, and this task stays in To do for the spring.

6. Replace TASK-8 with "TASK-8: Finish the preliminary PRD and submit."
   Due: Thu Dec 10, 11:59 PM. Acceptance items:
   - PRD.md marks what's still unconfirmed.
   - Each teammate has submitted the repository link where their instructor
     asked for it.
   Add this line under the task: "The recorded presentation moved to
   January, after the first stakeholder meeting."

7. In README.md, make these changes:
   - Delete the line that says to leave "Recorded presentation link" empty,
     and delete the "Recorded presentation link:" line in the Team section.
   - In "What's in this repository," add "meetings/ holds one folder per
     meeting, with its agenda, outreach, notes, and media."
   - In the dates under Tasks, replace the TASK-4 line with "Mon Dec 7,
     11:59 PM: TASK-4, the stakeholder email." Replace the TASK-5 line with
     "TASK-5, the written stand-up, was dropped." Replace the Dec 10 line
     with "Thu Dec 10, 11:59 PM: TASK-3, TASK-6, TASK-7, and TASK-8."
   - Under "Due Thu, Dec 10, 11:59 PM," replace the ISBA 4796 line with
     "ISBA 4796 students submit the repository link in Brightspace on Thu
     Nov 19 and again on Thu Dec 10."
   - In the list under "The repository holds:", replace the interview notes
     line with "Your meeting folder in meetings/, with the agenda, a record of
     your email, and a screenshot of the sent message." Change the reply line
     to say the reply is in the meeting folder. Delete the stand-up line and
     the recorded presentation line.

8. Leave TASK-1, TASK-2, and every other line in both files as they are.

Show me the diff. Wait for my review. Then commit with a message that starts
with TASK-4 and push to main.
```

## Collaborators

If `lontok` and `sam-lmu` aren't collaborators on your repository, add them
today. An invitation expires after seven days, so send it again if the first
one went unaccepted.

## ISBA 4796 students only

- The Dec 3 Brightspace entry for the stand-up link is gone.
- On Thu Dec 10, submit your repository link in Brightspace by 11:59 PM.
  Every student submits, even though your team shares one repository.
- We don't meet on Thu Dec 10. I read your repository in place of the
  questions I'd have asked in class.
- The updated syllabus is in the course repository.

ISBA 3720 students follow Prof Mukherjee's instructions for submitting.

If any of this is unclear, ask in Teams. This is a first pass at the new plan,
and I'll adjust it if something doesn't work for your team.

-greg
