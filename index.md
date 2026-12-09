# Manoa Notes Exchange

[![ci](https://github.com/manoa-notes-exchange/manoa-notes-exchange/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/manoa-notes-exchange/manoa-notes-exchange/actions/workflows/ci.yml)

## Table of contents

- [Overview](#overview)
- [Beyond the Basics](#beyond-the-basics)
- [Deployment](#deployment)
- [Project Management](#project-management)
- [User Guide](#user-guide)
- [Developer Guide](#developer-guide)
- [Community Feedback](#community-feedback)
- [Team](#team)
- [Team Contract](#team-contract)

## Overview

**The Problem:** Commercial study platforms lock peer-contributed material behind expensive paywalls and offer generic resources that do not match UH Mānoa course syllabi. As a result, UHM students waste valuable time hunting through scattered Discord channels, Google Drive links, and Lamaku course pages to find relevant study guides.

**The Solution:** An open-access, UHM-focused web application where students can centralize, search, and share course and instructor specific study materials for free. By saving their enrolled classes, students receive a personalized home feed featuring newly uploaded notes, exam reviews, and top-rated resources tailored directly to their current semester schedule.

## Beyond the Basics

* Report system so users can flag inappropriate material.
* Rating system for courses and instructors.
* Tracking system for available courses and instructors in a given semester.

## Deployment

Manoa Notes Exchange is live at [manoa-notes-exchange.vercel.app](https://manoa-notes-exchange.vercel.app). It's hosted on Vercel, with its PostgreSQL database on Neon. Vercel redeploys the site automatically whenever a change is merged into main; migrations go to Neon by hand, before merging.

The source code is in the [manoa-notes-exchange](https://github.com/manoa-notes-exchange/manoa-notes-exchange) repository, part of our [GitHub organization](https://github.com/manoa-notes-exchange).

## Project Management

We track our work as GitHub issues on a project board for each milestone, using Issue Driven Project Management.

- [Milestone 1 project board](https://github.com/orgs/manoa-notes-exchange/projects/1)
- [Milestone 2 project board](https://github.com/orgs/manoa-notes-exchange/projects/2)
- [Milestone 3 project board](https://github.com/orgs/manoa-notes-exchange/projects/3)

## User Guide

This section walks through the pages of Manoa Notes Exchange as of the end of Milestone 2 (November 30, 2026). The screenshots are from the live site.

**How the pages were designed:** We had Claude, an AI assistant made by Anthropic, generate mockup pages first. We gave it our project plan, the required features, and one main constraint: every page had to be rebuildable with the tools we learned in ICS 314. The mockups were revised and reviewed, then shared with the whole team for feedback, and rebuilt in Next.js.

**What's real so far:** Sign in, sign up and role-based access work against our PostgreSQL database. Anyone can search courses and open a course's page to see its shared materials, grouped by semester and instructor. Signed-in students can upload a link to a study material, save courses, and bookmark materials, and My Home shows what they saved. Admins can add semester offerings and instructors, and give an account instructor access. Instructors can mark materials in their own classes as outdated with a note. Rating materials, reporting materials, and a Profile page with real data are planned for Milestone 3.

**Checked against our class tools:** The pages are built with:

- **Bootstrap 5** for layout and styling (the same version our class template installs)
- **React Bootstrap** for cards, buttons, forms, tables and tabs
- **React Bootstrap Icons** for the icons and rating stars
- **Next.js and React** for the pages and components
- **TypeScript** with **ESLint** for the code and its style checks
- **PostgreSQL and Prisma** for users, courses, instructors, semester offerings, materials, saved courses, and bookmarks
- **Auth.js** from the template for sign in, sign up, change password, logged-in pages and the admin page
- **React Hook Form and Yup** for form validation
- **Vercel** to deploy the app, and **Playwright** to test it


### Landing Page

The landing page is what visitors see first. It explains what the site is for and has a course search box: typing a course code such as ICS 314 opens that course's page. Visitors can sign in or sign up from here, and signed-in users get a shortcut to My Home instead.

![Landing page](doc/m2-landing.png)

### Sign In

Existing users sign in with their email address and password to upload study materials, save courses, and bookmark materials.

![Sign In page](doc/m2-signin.png)

### Sign Up

New UHM students create an account with their email and password to contribute notes, save enrolled courses, and bookmark study guides.

![Sign Up page](doc/m2-signup.png)

### Search Courses

Search Courses lets anyone look up a course by department, number, and semester, reading live offerings directly from the database. Signed-in students can save a course from here.

![Search Courses page](doc/m2-search.png)

### Browse Course Material

Each course has its own page listing its shared study materials, grouped by semester offering and instructor. Each material links out to where it's hosted (Google Drive, Google Docs or GitHub). Signed-in students can bookmark materials, and an instructor can mark a material in their own class as outdated, with a note every student sees. Rating, reporting and filtering materials are planned for Milestone 3.

![Browse Course Material page](doc/m2-browse.png)

### Upload Course Material

Signed-in students share a link to their notes, study guides, practice problems or cheat sheets, tagged by course, semester and instructor. The menus only offer classes that exist, and links must be https and come from Google Drive, Google Docs or GitHub. Look-alike addresses are refused, and the server checks again before saving.

![Upload Course Material page](doc/m2-upload.png)

### User Home

After signing in, students see what's new in the courses they saved, along with their saved courses and bookmarked study materials.

![User Home page](doc/m2-home.png)

### Profile

Signed-in users have a Profile page showing their account email, with tabs for their uploads, saved items and ratings. The layout is in place; the tabs show sample data for now, and connecting them to each user's real data is planned for Milestone 3.

![Profile page](doc/m2-profile.png)

### Admin

Admins add semester offerings (a course, an instructor and a semester), including new instructors, and can link a user's account to an instructor's name to give them instructor access. Only accounts with the admin role can open this page. Reviewing reported materials and adding new courses are planned for Milestone 3.

![Admin page](doc/m2-admin.png)

### Privacy

The privacy page explains what account data Manoa Notes Exchange keeps, that study materials are shared as links rather than uploaded files, and what saved courses, bookmarks and instructor notes store.

![Privacy page](doc/m2-privacy.png)

## Developer Guide

Manoa Notes Exchange is built from the ICS 314 [Next.js application template](https://github.com/ics-software-engineering/nextjs-application-template). The code is in the [application repository](https://github.com/manoa-notes-exchange/manoa-notes-exchange). The full step-by-step guide, with troubleshooting, is in [docs/SETUP.md](https://github.com/manoa-notes-exchange/manoa-notes-exchange/blob/main/docs/SETUP.md).

### Installation and Local Setup

You'll need Node.js (v20 or later), Git, and PostgreSQL running locally.

1. **Clone the repository and install dependencies:**

   ```bash
   git clone https://github.com/manoa-notes-exchange/manoa-notes-exchange.git
   cd manoa-notes-exchange
   npm install
   ```

2. **Create a local database** (on WSL Ubuntu):

   ```bash
   sudo service postgresql start
   createdb manoa_notes
   ```

3. **Create your `.env` file** from the sample, then set `DATABASE_URL` to your local database and replace `AUTH_SECRET` with your own value (`openssl rand -base64 32`). `.env` is never committed.

   ```bash
   cp sample.env .env
   ```

4. **Create the tables and add the starter data:**

   ```bash
   npx prisma migrate dev
   npx prisma generate
   npm run seed
   ```

   The seed adds the demo accounts, courses, instructors and semester offerings from `config/settings.development.json`.

5. **Run the app** and open http://localhost:3000:

   ```bash
   npm run dev
   ```

### Modifying the System

Each change starts from a GitHub issue and is done on a branch named after it (for example `issue-48`). Before merging into main, run the checks that CI also runs:

```bash
npm run lint
npm run build
npm run playwright
```

[docs/BUILD-A-PAGE.md](https://github.com/manoa-notes-exchange/manoa-notes-exchange/blob/main/docs/BUILD-A-PAGE.md) walks through adding a page, and [docs/DATABASE.md](https://github.com/manoa-notes-exchange/manoa-notes-exchange/blob/main/docs/DATABASE.md) explains the tables and how to change them. A change that adds a migration is applied to the live database on Neon before it's merged.

## Community Feedback

Our current project has been voluntarily tested by multiple users outside of ICS 314. They provided feedback that may help us improve the customer experience. Here is a summary of the feedback they shared:

- **Landing page:** Improve functionality to the course search bar. The department search should also recognize partial department names (i.e., ENG) and suggest matching departments or course numbers to help users find courses faster.
- **Navigation:** Fix the navbar dropdown so it remains visible above page content when the navbar is compressed (this bug was spotted on My Home and Upload tab)
- **Uploading:** Clarify that shared links must lead to publicly accessible materials. Emphasize this requirement near the link field (highlight in red). Additionally, provide the warning when the description limit is reached once user types over the threshold.
- **Search Courses:** Use “All Departments” as the default filter when the user gets to this page, and sort departments alphabetically. Within each department, sort courses by course number. Add a rating filter for results (1-5 stars).
- **Admin:** Allow admins to remove instructors or revoke instructor access, and support removal of any course. Fix course and semester tracking so it reports the correct number of materials. Add a delete confirmation dialog that warns admins before removing a course.

## Team

* Leihani ([leihanitaylortabanera](https://github.com/leihanitaylortabanera))
* Jaymond ([jayguan1048](https://github.com/jayguan1048))
* Chance ([chancekiyoshi](https://github.com/chancekiyoshi))
* Kaipono ([KaiponoRees](https://github.com/kaiponorees))
* Tomoki ([tomokicheung](https://github.com/tomokicheung))

## Team Contract

Read our [Team Contract](https://docs.google.com/document/d/13HT4GIf2RV0KWBnbKVbAqYQeWA0VdIe-L-u_Q3Eze2A/edit?usp=sharing).
