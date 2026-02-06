<p align="center">
  <img src="icon.png" alt="Time Tracker" width="80">
</p>

<h1 align="center">Time Tracker</h1>

<p align="center">
  A standalone, locally-running time tracking web application with a weekly planner, project management, and comprehensive reporting.
</p>

<p align="center">
  <strong>No server required</strong> &middot; <strong>No build process</strong> &middot; <strong>Just open and use</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.0-4f46e5" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  <img src="https://img.shields.io/badge/dependencies-none*-brightgreen" alt="Dependencies">
  <img src="https://img.shields.io/badge/platform-browser%20%7C%20electron-blue" alt="Platform">
</p>

---

## Screenshots

| Dashboard | Week Planner |
|:---------:|:------------:|
| ![Dashboard](screenshots/dashboard.png) | ![Week Planner](screenshots/weekplanner.png) |

| Time Entries | Reports |
|:------------:|:-------:|
| ![Time Entries](screenshots/entries.png) | ![Reports](screenshots/reports.png) |

| Projects | Project Task Templates |
|:--------:|:---------------------:|
| ![Projects](screenshots/projects.png) | ![Task Templates](screenshots/templates.png) |

> **Note:** To add your own screenshots, create a `screenshots/` folder and save PNG images with the names shown above. Recommended size: 1200x800.

---

## Features

### Dashboard
- At-a-glance stats: today's hours, weekly hours, total entries, active projects
- Hours by project (doughnut chart) and daily hours (bar chart) for the current week
- Quick access to recent time entries

### Week Planner
- Full weekly timetable view (Mon–Sun, 06:00–20:00) with 30-minute slots
- **Click** an empty slot to create a new entry pre-filled with that day and time
- **Drag-select** across slots to create an entry spanning a time range
- **Drag-and-drop** entries to move them to a different day or time
- **Right-click** entries for a context menu: edit, copy, copy to next day, delete
- Project colour-coded entry blocks with daily hour totals
- Project filter and week navigation (previous / next / today)

### Time Entries
- Full list of all entries with filtering by date range, project, and free-text search
- Displays **Project - Task** format for clear identification
- Inline edit and delete actions
- Running totals for filtered results

### Projects
- Create projects with custom name, colour (hex picker), and status (active / archived)
- **Task templates** per project — pre-defined tasks that auto-populate when creating entries
- Default templates included: TechnicalLeadership, SWPM, Planning, Requirements, Architecture, Design, Software Development, System Commissioning, System Setup, System Test, FAT, SAT
- Add, remove, and reorder templates at any time

### Reports
- Time range selection: This Week, Week View (pick any week), This Month, This Quarter, This Year, or Custom Range
- **Hours by Project & Task** summary table — sorted by most time spent, with totals
- Charts: project breakdown (doughnut), task breakdown (horizontal bar), daily breakdown (bar)
- Detailed entries table with full filtering
- Export filtered reports as JSON

### Data Management
- All data stored in **browser LocalStorage** — no account, no cloud, fully private
- **Export** all data as JSON for backup
- **Import** JSON to restore or transfer data
- Clear all data with confirmation

### Progressive Web App (PWA)
- Installable as a desktop app from the browser
- Offline support via service worker caching
- Custom app icon

### Electron Desktop App
- Run as a native desktop application
- Build standalone executables for Windows, macOS, and Linux
- Pin to taskbar / dock for quick access

---

## Quick Start

### Option 1: Open in Browser (simplest)

1. Download or clone this repository
2. Double-click `index.html` to open in your default browser
3. Start tracking time — that's it!

```bash
git clone https://github.com/JoNnY0208/AI_dev_work_time_tracker.git
cd AI_dev_work_time_tracker
# Open index.html in your browser
```

### Option 2: Run as Electron Desktop App

```bash
git clone https://github.com/JoNnY0208/AI_dev_work_time_tracker.git
cd AI_dev_work_time_tracker

# Install dependencies (one-time)
npm install

# Run the app
npm start
```

### Option 3: Build a Standalone Executable

```bash
npm install

# Build for your platform
npm run build-win     # Windows (.exe)
npm run build-mac     # macOS (.app)
npm run build-linux   # Linux binary
npm run build-all     # All platforms

# Output goes to the dist/ folder
```

---

## Project Structure

```
time-tracker/
├── index.html        # Complete application (HTML + CSS + JS)
├── main.js           # Electron main process
├── package.json      # npm config & build scripts
├── manifest.json     # PWA manifest
├── sw.js             # Service worker for offline caching
├── icon.png          # Application icon (256x256)
├── requirements.md   # Original specification
└── .gitignore
```

**No build step, no framework, no compilation** — the entire application lives in `index.html` with inline `<style>` and `<script>` tags. The only external dependency is [Chart.js](https://www.chartjs.org/) loaded via CDN.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Storage | Browser LocalStorage |
| Desktop | [Electron](https://www.electronjs.org/) (optional) |
| PWA | Service Worker + Web App Manifest |

---

## Usage Guide

### Creating a Project

1. Go to **Projects** in the sidebar
2. Click **New Project**
3. Enter a name, pick a colour, and optionally modify the default task templates
4. Click **Save Project**

### Logging Time

**From the entry modal:**
1. Click **New Entry** in the top bar
2. Select a project, task, date, start/end time
3. Add tags and notes if needed
4. Click **Save Entry**

**From the Week Planner:**
- Click any empty time slot to create an entry at that time
- Drag across multiple slots to set a time range
- Drag existing entries to move them
- Right-click an entry to copy, edit, or delete it

### Viewing Reports

1. Go to **Reports** in the sidebar
2. Select a time range (or use **Week View** to pick a specific week)
3. Optionally filter by project
4. View charts, the **Hours by Project & Task** summary, and detailed entries
5. Click **Export JSON** to save the report

### Backing Up Data

1. Go to **Settings** in the sidebar
2. Click **Export All Data (JSON)** to download a backup
3. To restore, click **Import Data** and select a previously exported JSON file

---

## License

MIT
