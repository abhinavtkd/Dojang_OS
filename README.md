# Dojang OS

**A role-based operations app for a Taekwondo academy: attendance, fees, belt grading, a parent portal and tournament squads, in one place.**

> All people, phone numbers, emails, payment IDs and the academy itself in this repository are **dummy data** created for the demo.

---

## The problem

A small martial arts academy usually runs on a register book, a WhatsApp group and a spreadsheet of fees. That works until the academy grows past a few batches:

- **Coaches** lose class time taking attendance by hand.
- **The owner** cannot see at a glance who has paid, who is overdue and which students are ready for their next belt exam.
- **Parents** have to ask the front desk for receipts, schedules and grading dates.
- **Competition squads** are tracked separately from regular classes, so readiness and kit checks slip through.

## Who it is for

| User | What they need from the app |
|---|---|
| Academy owner / head instructor | A daily view of the business: fees, attendance, exam readiness, announcements |
| Coach | Fast attendance for the batch in front of them, notes on students |
| Parent | Their child's attendance, fee status, receipts, belt progress and schedule |
| Student | Their own belt journey, achievements and upcoming events |

## What the prototype does

- **Role switcher and sign-in** for admin, coach, parent and student, each landing on the screen that matters most to that role.
- **Admin dashboard** with the academy's key numbers and pending actions.
- **Coach attendance** built for one-tap marking during class.
- **Fees management** with due and overdue tracking, a UPI payment prompt, a WhatsApp fee reminder template and printable receipts.
- **Belt grading** that flags students ready for their next exam from time at current belt and attendance, plus a promotion certificate.
- **Parent portal** and **student view** with progress, attendance and achievements.
- **Batches and schedule**, **announcements**, **tournament squads** and an **organisation branding** panel so one install can serve more than one branch.
- A **design system sheet** documenting belt colour tokens and touch targets.

## Key product decisions

1. **Role-first navigation.** Every role gets a different home screen rather than one menu with everything in it, because a coach on the mat and a parent at home have very different jobs to do.
2. **Mobile-first, touch-friendly UI.** Attendance and fee checks happen on a phone at the dojang, so screens use large touch targets and a bottom navigation bar.
3. **Payments where parents already are.** Fee reminders and payment prompts use WhatsApp and UPI, which is how parents in India already pay and talk to the academy.
4. **Belt readiness as a rule, not a guess.** Exam readiness is derived from data the app already holds, so the instructor reviews a shortlist instead of building one.

## Current status

This is a **clickable front-end prototype**. Data lives in the browser from a sample data file; there is no backend or login service yet.

## What I would build next

- A real backend (authentication, a database and role-based access) so the academy can run on live data.
- Payment confirmation linked to receipts, so fees are marked paid without manual entry.
- Success measures to track from day one: weekly time spent on attendance and fee follow-up, share of fees paid on time, and parent portal weekly active use.

## Tech stack

React 19, TypeScript, Vite and Tailwind CSS, with Motion for animation and Lucide icons. Built with AI-assisted development (Google AI Studio).

## Run it locally

```bash
npm install
npm run dev
```

The app opens on port 3000.
