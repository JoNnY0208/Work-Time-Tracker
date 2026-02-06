\# Specification for Time Tracking Web Application (v1.2)



\## Overview

Create a standalone, locally-running time tracking web application using HTML, CSS, and JavaScript. The app should be a \*\*single HTML file\*\* (or minimal file structure) that runs directly in a browser without any build process, compilation, or Node.js dependencies. It should function as a Progressive Web App (PWA) with manual time entry capabilities, flexible project/task management, and comprehensive reporting features.



\## Core Requirements



\### 1. Technology Stack

\- \*\*Frontend\*\*: Pure HTML5, CSS3, and vanilla JavaScript (no framework dependencies)

\- \*\*No Build Process\*\*: No npm, webpack, babel, or any compilation required

\- \*\*No Node.js\*\*: Application runs directly by opening `index.html` in a browser

\- \*\*Storage\*\*: Browser LocalStorage for persistence

\- \*\*Deployment\*\*: Single HTML file (or simple file structure with CDN resources)

\- \*\*Export Format\*\*: JSON for data backup and portability

\- \*\*Charts\*\*: Chart.js loaded via CDN (https://cdn.jsdelivr.net/npm/chart.js)



\### 2. File Structure

\*\*Option A - Single File (Recommended for simplicity)\*\*:

```

time-tracker.html (contains all HTML, CSS inline in <style>, and JS inline in <script>)

```



\*\*Option B - Minimal Structure (for better organisation)\*\*:

```

/time-tracker/

├── index.html (main file)

├── manifest.json (PWA manifest)

├── sw.js (service worker - optional for PWA)

└── icons/ (PWA icons - optional)

&nbsp;   ├── icon-192.png

&nbsp;   └── icon-512.png

```



\*\*All external libraries loaded via CDN\*\*:

\- Chart.js: `https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js`

\- No other dependencies required



\### 3. Running the Application

\*\*User instructions should be simple\*\*:

1\. Download the `index.html` file (or `time-tracker.html` if single file)

2\. Double-click the file to open in default browser

3\. Alternatively: Right-click → Open with → Chrome/Firefox/Edge

4\. Bookmark the file location for easy access

5\. Optional: Install as PWA for desktop app experience



\*\*No installation required, no command line, no server needed.\*\*



\### 4. Data Structure



\#### Projects

\- Dynamic creation/deletion of projects

\- Each project should contain:

&nbsp; - Project name

&nbsp; - Project colour/identifier (hex colour picker)

&nbsp; - Associated task templates

&nbsp; - Project metadata (creation date, status)

&nbsp; - Template management system



\#### Task Templates

\- Each project has an editable task template

\- Template can be modified at any time

\- New time entries use current template state

\- Template properties:

&nbsp; - Task name

&nbsp; - Default tags

&nbsp; - Order/priority

\- When creating time entry, tasks populate from current template but can be customised

