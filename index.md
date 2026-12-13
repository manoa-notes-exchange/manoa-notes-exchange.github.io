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

**The Solution:** An open-access, UHM-focused web application where students can centralize, search, and share course and instructor specific study materials for free. By saving their enrolled classes, students get a personalized home page with the newest uploads in those courses, and they can rate courses and materials so the most helpful ones are easy to find.

## Beyond the Basics

* Report system so users can flag inappropriate material.
* Rating system for courses and individual materials.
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

This section walks through the pages of Manoa Notes Exchange as of the end of Milestone 3 (December 12, 2026). The screenshots are from the live site. The test accounts and test entries in them (such as john@foo.com and some of the instructor names) are ones the team added while checking each feature, and one email address is blurred.

**How the pages were designed:** We had Claude, an AI assistant made by Anthropic, generate mockup pages first. We gave it our project plan, the required features, and one main constraint: every page had to be rebuildable with the tools we learned in ICS 314. The mockups were revised and reviewed, then shared with the whole team for feedback, and rebuilt in Next.js.

**What's real so far:** Sign in, sign up (limited to hawaii.edu addresses) and role-based access work against our PostgreSQL database. Anyone can search and sort courses, and open a course's page to see its shared materials, filtered by instructor, type and semester and sorted by rating. Signed-in students can upload a link to a study material, rate courses and materials, save courses, bookmark materials, and report a material to the admins. My Home shows what's new in their saved courses, and Profile shows their own uploads and ratings. Admins review reports, remove materials, add and rename courses and instructors, delete empty ones, add semester offerings, and approve instructor requests. Instructors can mark materials in their own classes as outdated with a note.

**Checked against our class tools:** The pages are built with:

- **Bootstrap 5** for layout and styling (the same version our class template installs)
- **React Bootstrap** for cards, buttons, forms, tables and tabs
- **React Bootstrap Icons** for the icons and rating stars
- **Next.js and React** for the pages and components
- **TypeScript** with **ESLint** for the code and its style checks
- **PostgreSQL and Prisma** for users, courses, instructors, semester offerings, materials, saved courses, bookmarks, ratings and reports
- **Auth.js** from the template for sign in, sign up, change password, logged-in pages and the admin page
- **React Hook Form and Yup** for form validation
- **Vercel** to deploy the app, and **Playwright** to test it


### Landing Page

The landing page is what visitors see first. It explains what the site is for and has a course search box: typing a course code such as ICS 314 opens that course's page. Visitors can sign in or sign up from here, and signed-in users get a shortcut to My Home instead.

![Landing page](doc/m3-landing.png)

### Sign In

Existing users sign in with their email address and password to upload study materials, save courses, and bookmark materials.

![Sign In page](doc/m3-signin.png)

### Sign Up

New UHM students create an account with their hawaii.edu email and a password to contribute notes, save enrolled courses, and bookmark study guides. Other email addresses are refused, both in the form and again on the server, and an email that already has an account gets a message instead. Checking "I teach at UH" sends an instructor request to the admins; it doesn't give instructor access by itself.

![Sign Up page](doc/m3-signup.png)

### Search Courses

Search Courses lets anyone look up a course by department, number, and semester, and sort the results by course code or by rating. Each course card shows its average rating and number of ratings. It opens on all departments. Signed-in students can save a course from here.

![Search Courses page](doc/m3-search.png)

### Browse Course Material

Each course has its own page listing its shared study materials. Students can filter them by instructor, type and semester, and sort them by rating. Each material shows its title, its semester and instructor, its average rating, and a link labeled by where it's hosted (Google Docs, Slides, Sheets, Drive or GitHub). Signed-in students can rate the course and each material from 1 to 5 stars, bookmark materials, and report a material with a reason, such as a copied exam or textbook pages. An instructor can mark a material in their own class as outdated, with a note every student sees.

![Browse Course Material page](doc/m3-browse.png)

### Upload Course Material

Signed-in students share a link to their notes, study guides, practice problems or cheat sheets, tagged by course, semester and instructor. The menus only offer classes that exist, and links must be https and come from Google Drive, Google Docs, Slides or Sheets, or GitHub. Look-alike addresses are refused, and the server checks again before saving. If an instructor isn't listed yet for that course and semester, students can add them by name.

![Upload Course Material page](doc/m3-upload.png)

### User Home

After signing in, students see the five newest uploads in the courses they saved, along with their saved courses and bookmarked study materials.

![User Home page](doc/m3-home.png)

### Profile

Signed-in users have a Profile page showing their account email and role, with tabs for the materials they uploaded and the ratings they've given.

![Profile page](doc/m3-profile.png)

### Admin

Only accounts with the admin role can open this page. It has three tabs.

**Reports** lists open reports, newest first, with the material, its course, who reported it, the reason and the date. Keep closes the report and leaves the material up. Remove hides the material from every page; it isn't deleted, and nothing else is lost. Admins can also remove a material straight from its course page.

![Admin Reports tab](doc/m3-admin-reports.png)

**Courses and semesters** is where admins add a course and add a semester offering (a course, an instructor and a semester), including a new instructor. Each course shows how many materials it has, matching its course page, with any an admin removed counted separately. Courses and instructors can be renamed to fix a typo. A course with no materials, or an instructor who teaches no semesters, can be deleted, after a confirmation step.

![Admin Courses and semesters tab](doc/m3-admin-courses.png)

**Users** lists every account with its role. Instructor requests from sign-up show as Pending, and an admin can make the account an instructor by linking it to an instructor's name, or dismiss the request.

![Admin Users tab](doc/m3-admin-users.png)

### Privacy

The privacy page explains what account data Manoa Notes Exchange keeps, that study materials are shared as links rather than uploaded files, and what saved courses, bookmarks, ratings, reports, instructor requests and instructor notes store.

![Privacy page](doc/m3-privacy.png)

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

**After pulling changes from main,** update your local database and Prisma's generated code before running the app. If someone added a migration, skipping the second command makes the build fail with unknown fields:

```bash
npx prisma migrate dev
npx prisma generate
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

**Where things stand on this feedback (December 12, 2026):**

- **Done:** Search Courses opens on all departments, and courses can be sorted by course code or by rating (highest, lowest, most ratings).
- **Done:** Admins can delete a course that has no materials and an instructor who teaches no semesters, each after a confirmation step, and the course list shows how many materials each course has.
- **Not yet:** revoking instructor access, and a rating filter (sorting by rating is available). The other suggestions are on our list for future work.

## Team

* Leihani ([leihanitaylortabanera](https://github.com/leihanitaylortabanera))
* Jaymond ([jayguan1048](https://github.com/jayguan1048))
* Chance ([chancekiyoshi](https://github.com/chancekiyoshi))
* Kaipono ([KaiponoRees](https://github.com/kaiponorees))
* Tomoki ([tomokicheung](https://github.com/tomokicheung))

## Team Contract

Read our [Team Contract](https://docs.google.com/document/d/13HT4GIf2RV0KWBnbKVbAqYQeWA0VdIe-L-u_Q3Eze2A/edit?usp=sharing).
