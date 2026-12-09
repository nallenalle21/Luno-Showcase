<p align="center">
  <img src="media/luno-logo.svg" width="140" alt="Luno logo">
</p>

# Luno

**A booking marketplace app that connects customers with beauty freelancers: nail techs, lash artists, make-up
artists, tooth gem artists and more.**
Built with React Native (Expo), TypeScript and Supabase by a team of four.

> The source code is private because the app is headed for the App Store.

<p align="center">
  <img src="media/explore.jpg" width="30%" alt="Explore: an inspiration feed of freelancers' work">
  <img src="media/book.jpg" width="30%" alt="Book: find a service on the map and see the next free times">
  <img src="media/profile.jpg" width="30%" alt="A freelancer's profile with portfolio and a book button">
</p>
<p align="center">
  <img src="media/calendar.jpg" width="30%" alt="Calendar with booking activity and the day's bookings">
  <img src="media/chats.jpg" width="30%" alt="Chats with booking requests and offers">
  <img src="media/boards.jpg" width="30%" alt="Saved inspiration boards">
</p>

## The app

**For customers:** browse and search freelancers by name, area or service, save favourite looks to boards, book
appointments, chat with the freelancer and get booking reminders.

**For freelancers:** onboarding, a portfolio and certificates, services and prices, a booking calendar that can add
bookings to the phone's calendar, booking requests and offers sent in chat, bookkeeping and business insights.

**For the team:** an admin area with user management, bookings, revenue, and safety tools for reports and blocking.

## What I built

For a good part of my work I used [Claude Code](https://claude.com/claude-code) (Anthropic's AI coding assistant) as a pair programmer:
I decided what to build and how it should work, and reviewed and tested the result. My parts:

- **Project foundation:** the initial app structure, login, and the separate experiences for customers and freelancers
- **Calendar:** Apple-style Compact, Stacked, Details and Day views, plus adding bookings to the phone's own calendar
- **Booking flow:** booking requests, booking offers sent inside the chat, and cancellations
- **Explore:** Instagram-style search for freelancers
- **Admin and trust & safety:** the admin area, reporting, blocking, account deletion and message likes
- **Design:** the overall look, colours, themes and views

## Engineering highlights

| | |
|---|---|
| **Scale** | About 22k lines of TypeScript, almost 100 screens and components |
| **Backend** | Supabase (Postgres, Auth, Storage) with 26 SQL scripts |
| **Security** | Row Level Security policies and `SECURITY DEFINER` functions, so the public client key can only reach what each user is allowed to see |
| **Native features** | Photo picking with cropping, location, device calendar, local notifications |
| **Delivery** | EAS Build for iOS and Android |

**Architecture:**

```
screens/      UI per feature: Explore, Bookings, Calendar, Chats, Profile, Admin
components/   Reusable UI: booking flow, calendar views, dialogs, image cropper
services/     One module per domain (booking, offers, reports, insights...) wrapping Supabase
supabase/     SQL: tables, RLS policies, and Postgres functions for search, stats and insights
```

Most of the data logic, such as searching bookable freelancers, business insights and admin statistics, runs as
Postgres functions instead of in the client. That keeps the app thin and the rules enforced on the server.

## Tech

React Native · Expo · TypeScript · Supabase (PostgreSQL, Auth, Storage, RLS) · React Navigation · Zustand · EAS

## About

Showcase by **Kalle Schylander** · [GitHub profile](https://github.com/nallenalle21)
