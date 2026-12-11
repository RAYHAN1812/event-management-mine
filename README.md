# 🎉 Event Management Platform (Next.js)

A full-stack event platform built with the **Next.js App Router**: browse events, sign in with Google or email, and create and manage your own events.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth.js-000000?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

## ✨ Features

- 🔐 **Authentication** with NextAuth (Google) and Firebase, including login and register pages
- 📅 **Events** — public event list and detail pages
- ➕ **Add event** and 🗂️ **Manage events** pages, protected for signed-in users
- ℹ️ About and contact pages, shared navbar and footer
- 🔔 Toast notifications and a responsive Tailwind UI

## 🗺️ Pages

| Route | Page |
| --- | --- |
| `/` | Home |
| `/events`, `/events/[id]` | Event list and details |
| `/login`, `/register` | Authentication |
| `/add-event` 🔒 | Create an event |
| `/manage-events` 🔒 | Edit or delete your events |
| `/about`, `/contact` | Information pages |

## 🚀 Getting started

```bash
git clone https://github.com/RAYHAN1812/event-management-mine.git
cd event-management-mine
npm install
npm run dev   # http://localhost:3000
```

Create `.env.local`:

| Variable | Description |
| --- | --- |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth credentials for NextAuth |
| `NEXT_PUBLIC_API_URL` | URL of the [events API server](https://github.com/RAYHAN1812/next-js-server) |

## 🛠️ Tech stack

Next.js · React · Tailwind CSS · NextAuth.js · Firebase · Axios · react-hot-toast · react-icons

---

<p align="center">Built by <a href="https://github.com/RAYHAN1812">Md Rayhan</a> · <a href="https://www.linkedin.com/in/md-rayhan-96212b1b7/">LinkedIn</a></p>
