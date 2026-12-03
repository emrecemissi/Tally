# Tally

**A mobile-first tracker for time, daily habits and weekly plans.**

Tally started as a personal tool. I was looking for a simple alternative to time trackers like Toggl and Boosted: something that lets me start a timer with one tap, see where my week actually went, and keep an eye on small daily habits such as drinking enough water. Over time it grew into a small planning tool that compares what I planned with what I actually did.

**Live demo:** https://emrecemissi.github.io/Tally/

The demo is preloaded with four months of sample data, so every chart and insight is filled from the first visit. A short "Try the demo" card on the first screen walks new visitors through the main features. Anything you change is saved only in your own browser, and **Reset** restores the sample data.

---

## Features

### Time tracking
- **One-tap timer.** Tap a project to start, tap again to stop. Only one timer runs at a time; switching projects stops the previous one.
- **Pomodoro mode.** 25-minute focus rounds with 5-minute breaks and a 15-minute long break after every fourth round. Only focus time is logged. Rounds can be skipped.
- **Manual entries.** Add past sessions with a date, start and end time, and an optional note. Sessions that cross midnight are handled automatically.
- **Notes.** Attach a short note to any entry ("Report draft", "Module 3") to remember what you worked on.
- **Weekly goals.** Give a project a weekly target in hours and follow the progress bar on its tile.

### Daily trackers
- **Custom trackers.** Track anything you count daily, with your own name, unit, daily goal, quick-add amount and colour. The demo includes *Water* (ml) and *Steps*.
- **Streaks.** Consecutive days on which the goal was met.
- **7-day history** on every tracker card.

### Calendar and planning
- **Day and week views.** The week view gives the overview; the day view shows each block with its project, time and note.
- **Two lanes per day:** light outlined blocks for **planned** time, solid blocks for **tracked** time. Plan and reality sit side by side.
- **Tap to plan.** Tap an empty slot to plan a block at that time.
- **Recurring plans.** Repeat a block every day, on weekdays or weekly, for 2 to 12 weeks, and delete a series from any point onward.
- **Start from the plan.** Today's planned blocks can start the timer directly, and the next planned block appears at the top of the screen.
- **Plan vs. tracked.** Planned and tracked hours per project for each week, with an overall completion rate.
- **Export plans** in Google Calendar's import format.

### Insights
- Focus time over the last 7 days compared with the 7 days before.
- Most focused day and most productive two-hour window.
- How closely the week's plan has been followed, and where the biggest gap is.
- Weekly goals on track, pomodoro rounds completed, active streaks.
- **Heatmap** of working hours by weekday and time of day over the last 8 weeks.

### Overview and history
- Totals and daily averages for today, 7 days, 30 days, 3 months, this year or all time.
- Stacked bar chart by project that switches between daily, weekly and monthly bars depending on the range.
- Month-by-month entry log grouped by day.
- **CSV export** of tracked time, plans and tracker values (available in the hosted Claude version of the demo).

### Design
- Four tabs: **Today** (timer, projects and daily trackers), **Calendar**, **Overview** and **Insights**. Each tab has its own link, e.g. `#calendar`.
- Mobile first and usable with one hand, with a two-column layout on wider screens.
- Light and dark mode that follows the system setting.
- Soft pastel palette; every project and tracker keeps its own colour across tiles, calendar and charts.

---

## How it is built

- **A single HTML file:** HTML, CSS and vanilla JavaScript, with no frameworks and no build step.
- **Charts and calendar** are drawn by hand with SVG and CSS, without chart libraries.
- **Storage:** the demo keeps its data in the browser's `localStorage`. My personal version stores data in a private, per-user database, grouped into one document per month so it stays fast after years of use.
- **Sample data** is generated on load, relative to the current date, so the demo always looks current.

## Run it locally

Download `index.html` and open it in any modern browser. Nothing to install.

## How it was made

I designed the product and its features, and built it iteratively with Claude (Anthropic) as an AI pair-programming partner: I defined what the tool should do and how it should feel, tested each version on my own phone in daily use, and decided what to add next.

## Ideas for later

- Sync between devices with an account.
- Reminders for planned blocks.
- Tags across projects (for example *deep work* vs. *admin*).
- Monthly review e-mail.
