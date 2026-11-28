# Manoa Notes Exchange

[![ci](https://github.com/manoa-notes-exchange/manoa-notes-exchange/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/manoa-notes-exchange/manoa-notes-exchange/actions/workflows/ci.yml)

## Table of contents

- [Overview](#overview)
- [Beyond the Basics](#beyond-the-basics)
- [Deployment](#deployment)
- [Project Management](#project-management)
- [User Guide](#user-guide)
- [Developer Guide](#developer-guide)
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

## User Guide

This section walks through the pages of Manoa Notes Exchange as of Milestone 2. The screenshots are from the live site.

**How the pages were designed:** We had Claude, an AI assistant made by Anthropic, generate mockup pages first. We gave it our project plan, the required features, and one main constraint: every page had to be rebuildable with the tools we learned in ICS 314. The mockups were revised and reviewed, then shared with the whole team for feedback, and rebuilt in Next.js.

**What's real so far:** Sign in, sign up, password changes, and role-based access control work end-to-end against our PostgreSQL database. Students can search courses by department, number, and semester, view course offerings and instructor ratings, upload study materials, save courses, bookmark materials, and submit reports. Admins can review reported materials (keeping or removing them), add new semester offerings, and manage users.

**Checked against our class tools:** The pages are built with:

- **Bootstrap 5** for layout and styling (the same version our class template installs)
- **React Bootstrap** for cards, buttons, forms, tables and tabs
- **React Bootstrap Icons** for the icons and rating stars
- **Next.js and React** for the pages and components
- **TypeScript** with **ESLint** for the code and its style checks
- **PostgreSQL and Prisma** for courses, instructors, semester offerings, materials, ratings, reports, saved courses, and bookmarks
- **Auth.js** from the template for sign in, sign up, change password, logged-in pages and the admin page
- **React Hook Form and Yup** for form validation
- **Vercel** to deploy the app, and **Playwright** to test it


### Landing Page

The landing page is what visitors see first. It explains what the site is for and gives them a place to sign in, sign up, or search for a course.

![Landing page](doc/m2-landing.png)

### Sign In

Existing users sign in with their email address and password to access their personalized home feed, upload study materials, rate courses, and manage bookmarks.

![Sign In page](doc/m2-signin.png)

### Sign Up

New UHM students create an account with their email and password to contribute notes, save enrolled courses, and bookmark study guides.

![Sign Up page](doc/m2-signup.png)

### Search Courses

Search Courses lets anyone look up a course by department, number, and semester, reading live offerings directly from the database.

![Search Courses page](doc/m2-search.png)

### Browse Course Material

Each course has its own page listing shared study materials, semester offerings, and ratings. Students can save the course, rate the course and its instructors, bookmark materials, and report anything that looks like a copied exam, textbook pages, or spam.

![Browse Course Material page](doc/m2-browse.png)

### Upload Course Material

Logged-in students share notes, study guides, and practice problems through this form, tagged by course, instructor, and semester, and saved directly to the database.

![Upload Course Material page](doc/m2-upload.png)

### User Home

After signing in, students see what's new in the courses they saved, along with their saved courses and bookmarked study materials.

![User Home page](doc/m2-home.png)

### Admin

Admins review reported materials and decide whether to keep or remove them, add new semester offerings and instructors to the catalog, and manage user accounts. Only accounts with the admin role can open this page.

![Admin page](doc/m2-admin.png)

### Privacy

The privacy page explains what account and usage data Manoa Notes Exchange collects, how study materials are shared, and how users can manage or remove their content.

![Privacy page](doc/m2-privacy.png)

## Developer Guide

Manoa Notes Exchange is built from the ICS 314 [Next.js application template](https://github.com/ics-software-engineering/nextjs-application-template). The code is in the [application repository](https://github.com/manoa-notes-exchange/manoa-notes-exchange).

### Installation and Local Setup

1. **Clone the repository and install dependencies:**
   ```bash
   git clone [https://github.com/manoa-notes-exchange/manoa-notes-exchange.git](https://github.com/manoa-notes-exchange/manoa-notes-exchange.git)
   cd manoa-notes-exchange
   npm install
   