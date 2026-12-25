# NIC Issues Dashboard

![Project](https://img.shields.io/badge/Project-NIC%20Issues%20Dashboard-126dde)
![Type](https://img.shields.io/badge/Type-Static%20Web%20Application-05a58b)
![Data](https://img.shields.io/badge/Data-Local%20Excel%20Processing-orange)

## Live Website

[Open the NIC Issues Dashboard](https://trek2terminal.github.io/NIC-Issues-Dashboard/)

A professional, browser-based operations dashboard for reviewing NIC installation field issues. Upload an `.xlsx` or `.xls` field activity workbook to transform issue records into KPIs, status and category charts, resolution trends, recent activity, and a searchable, filterable record table.

The application is fully client-side: workbook data is parsed and analyzed in the browser. It does not send the uploaded file to an application server or database.

---

## Table of Contents

- [Live Website](#live-website)
- [Dashboard Preview](#dashboard-preview)
- [Why This Dashboard Exists](#why-this-dashboard-exists)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Workbook Requirements](#workbook-requirements)
- [Metric Definitions](#metric-definitions)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running Locally](#running-locally)
- [Deploying](#deploying)
- [Data and Privacy](#data-and-privacy)
- [Browser and Accessibility](#browser-and-accessibility)
- [Problems and Solutions](#problems-and-solutions)
- [Known Limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

---

## Dashboard Preview

The interface is organized into four operational views:

1. **Management overview** - headline issue and resolution KPIs
2. **Visual analysis** - status, category, resolution, and timeline charts
3. **Recent activity** - latest dated workbook records
4. **Issue register** - searchable and paginated record detail

The UI includes responsive layouts for desktop and mobile, light and dark themes, chart view controls, loading feedback, file replacement confirmation, guided onboarding, print/PDF export, and empty/error states.

---

## Why This Dashboard Exists

Field teams commonly maintain NIC installation issues in Excel. A standalone spreadsheet can make it difficult to answer operational questions quickly, especially when stakeholders need a common, presentation-ready view.

This dashboard addresses those problems:

| Operational problem | Dashboard solution |
|---|---|
| Issue counts are spread across workbook rows | Consolidated KPI cards provide a single overview |
| Resolution status is difficult to compare | Status grouping, donut charts, and bar charts show the distribution |
| Categories are hard to rank visually | Top categories are ranked and presented in multiple chart formats |
| Reported and resolved values are difficult to reconcile | A reported-versus-resolved gauge and timeline compare both measures |
| Large records are inconvenient to review | The issue register supports search, status filters, and pagination |
| Recurring updates require manual formatting | Uploading a new workbook refreshes the complete dashboard |
| Desktop-only spreadsheet views limit field access | A responsive web interface works across screen sizes |
| Sensitive field data should not leave the device | Workbook parsing runs locally in the browser |

---

## Key Features

### Workbook import

- Drag-and-drop Excel upload
- Browse/upload file controls
- View Demo Data loads 30 clearly labeled fictional examples based on common NIC installation workbook issue patterns through the same dashboard pipeline as an uploaded workbook
- `.xlsx` and `.xls` support
- 25 MB maximum file size
- Workbook format validation
- Automatic worksheet selection
- Case-insensitive and whitespace-tolerant header matching
- Replacement confirmation when a workbook is already loaded
- Clear/reset dashboard action

### Executive KPIs

- **Issues Reported** - sum of the `Complaint Raised` values
- **Issues Resolved** - sum of the `Resolved` values
- **Completed Records** - count of rows grouped as Completed
- **Pending Issues** - count of rows grouped as Pending
- **In Progress / Other** - count of remaining status buckets
- Animated counters and compact trend sparklines

### Charts and analysis

- Issue resolution status:
  - Donut view
  - Horizontal/vertical bar view
- Issues by category:
  - Ranked category bar view
  - Category donut view
  - Automatic grouping of lower-ranked categories as “Other categories”
- Reported versus resolved:
  - Resolution percentage gauge
  - Side-by-side bar view
- Timeline:
  - Weekly buckets for shorter date ranges
  - Monthly buckets for ranges longer than 90 days
  - Line view and area view
- Recent activity ticker based on the six newest dated records
- Automatic chart view rotation every ten seconds

### Record management

- Search across every uploaded row
- Filter by the exact status values present in the workbook
- 10 records per page
- Previous/next pagination
- Classification color indicators
- Status-specific tags
- Formatted Excel date values
- Indian-style number formatting

### User experience

- Light and dark themes
- Theme persistence using `localStorage`
- Responsive desktop, tablet, and mobile layouts
- Guided four-step onboarding
- Loading progress and validation states
- Synthetic demo records based on NIC installation issue types, field actions, resolutions, and statuses for exploring the dashboard without a workbook
- Success and error toasts
- Print/browser Save-as-PDF support
- Reduced-motion support
- Keyboard support for the upload drop zone

---

## Technology Stack

| Area | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3, CSS variables, responsive media queries, print/browser rendering |
| Application logic | Vanilla JavaScript (ES2015+) |
| Excel parsing | [SheetJS / XLSX 0.18.5](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js) |
| Charts | Native HTML/CSS and inline SVG |
| Icons | Inline SVG |
| Fonts | DM Sans and Space Grotesk via Google Fonts |
| State | In-memory JavaScript state |
| Preferences | Browser `localStorage` |
| Backend | Not required |
| Build tooling | None |
| Package manager | None |

This project intentionally avoids a framework and build pipeline. It can run directly as a static web page or from any static hosting provider.

---

## How It Works

```text
Excel file
   |
   | browser File API
   v
SheetJS workbook reader
   |
   | worksheet and header detection
   v
Normalized row objects
   |
   | field lookup + status classification
   v
Dashboard state
   |
   +--> KPIs
   +--> Status chart
   +--> Category chart
   +--> Resolution gauge
   +--> Timeline
   +--> Activity ticker
   +--> Search/filter/pagination
```

### Worksheet selection

The application examines each worksheet and scores it by how many expected columns appear in the first row. The highest-scoring worksheet becomes the data source.

This allows a workbook to contain summary or supporting sheets without silently choosing an empty or unrelated sheet.

### Header matching

Headers are normalized as follows:

- Trimmed
- Converted to lowercase
- Collapsed multiple spaces

The dashboard first performs an exact normalized match, then falls back to partial header matching. This tolerates case and spacing differences while still requiring the workbook to resemble the NIC field activity format.

### Local render pipeline

1. Validate the file extension and size
2. Read the file through `File.arrayBuffer()`
3. Parse the workbook with SheetJS
4. Select the best matching worksheet
5. Build a normalized header map
6. Validate required fields
7. Remove rows without a serial number
8. Aggregate and render dashboard components
9. Apply search and status filters to the record table

---

## Workbook Requirements

The source workbook should use a header row containing the following columns:

| Workbook column | Used for |
|---|---|
| `Sl. No.` | Unique/visible record identifier |
| `Date` | Timeline and recent activity |
| `Activity` | Recognized field-activity field |
| `Issue Classification` | Category charts and table grouping |
| `Problem Description` | Record detail and activity text |
| `Impact` | Record detail |
| `Immediate Action Taken` | Recognized field-activity field |
| `Final Resolution` | Recognized field-activity field |
| `Attented by` | Recognized field-activity field |
| `Complaint Raised` | Numeric reported count |
| `Resolved` | Numeric resolved count |
| `Staff attended` | Recognized field-activity field |
| `Status` | Status KPIs, chart grouping, and filtering |

> The source header name `Attented by` is intentionally spelled exactly as it appears in the project implementation. Header matching is flexible about case and spacing, but not spelling corrections.

### Minimum recognized structure

At least three of these four fields must be recognizable:

- `Sl. No.`
- `Issue Classification`
- `Problem Description`
- `Status`

Rows without a value in `Sl. No.` are excluded from the dashboard data set.

### Supported file limits

| Constraint | Value |
|---|---|
| Extensions | `.xlsx`, `.xls` |
| Maximum size | 25 MB |
| Numeric fields | Values containing commas are normalized before conversion |
| Blank numeric fields | Treated as `0` |
| Date formats | Excel Date objects, serial values, `DD/MM/YYYY`, `DD-MM-YYYY`, ISO-like dates, and JavaScript-readable date strings |

### Example structure

| Sl. No. | Date | Issue Classification | Problem Description | Impact | Complaint Raised | Resolved | Status |
|---:|---|---|---|---|---:|---:|---|
| 1 | 15-01-2026 | Network | Connectivity issue at site | Service unavailable | 1 | 1 | Completed |
| 2 | 16-01-2026 | Equipment | Required component unavailable | Installation delayed | 1 | 0 | Pending |

---

## Metric Definitions

| Metric | Calculation |
|---|---|
| Issues Reported | Sum of numeric values in `Complaint Raised` |
| Issues Resolved | Sum of numeric values in `Resolved` |
| Resolution rate | `Issues Resolved / Issues Reported × 100`, rounded |
| Completed Records | Count of rows whose status contains `complete` |
| Pending Issues | Count of rows whose status contains `pending` |
| In Progress / Other | Count of rows not grouped as Completed or Pending |
| Issue category count | Number of rows in each `Issue Classification` value |
| Timeline reported | Sum of `Complaint Raised`, grouped by week or month |
| Timeline resolved | Sum of `Resolved`, grouped by week or month |

Status grouping is case-insensitive:

- Contains `complete` → Completed
- Contains `progress` → In Progress
- Contains `pending` → Pending
- Everything else → Other

> “Reported,” “Resolved,” “Completed,” and “Pending” are calculated independently. A resolved numeric value may be lower or higher than the total row count, and `Pending` is based on status text rather than the numeric difference.

---

## Project Structure

```text
NIC-Issues-Dashboard/
├── index.html        # Complete application: markup, styles, charts, parsing, and behavior
├── favicon.svg       # Browser tab icon
├── yitran-dark.png   # Dark-theme logo asset
└── README.md         # Project documentation
```

There are no separate source folders, framework components, npm dependencies, or generated build files.

---

## Getting Started

### Requirements

- A modern web browser
- Internet access for the SheetJS and Google Fonts CDNs
- An Excel workbook matching the documented header structure

### Quick start

1. Download or clone the repository.
2. Open `index.html` in a browser.
3. Upload an Excel field activity workbook.
4. Review KPIs and charts.
5. Search or filter issue records in the issue register.
6. Use the browser print dialog to save the dashboard as PDF.

> Opening directly from disk is supported for the static page, but serving it through a local web server is recommended for the most predictable browser behavior.

---

## Running Locally

### Option 1: Python

```powershell
cd E:\NIC-Issues-Dashboard\NIC-Issues-Dashboard
python -m http.server 8080
```

Open:

```text
http://localhost:8080
```

### Option 2: Node.js

If a static server package is already available:

```powershell
npx serve .
```

### Option 3: VS Code

Open the project in VS Code and use a live-server or static preview extension. The project itself does not require any VS Code extension.

---

## Deploying

Because the project is a static application, it can be deployed to GitHub Pages, Netlify, Vercel, Azure Static Web Apps, IIS, or any basic web host.

Example GitHub Pages setup:

1. Push `index.html`, `favicon.svg`, and `yitran-dark.png` to the repository.
2. Open repository **Settings → Pages**.
3. Select the deployment source as a branch and root folder.
4. Save and wait for GitHub Pages to publish the site.

No environment variables, database migrations, API credentials, or server-side runtime are required.

---

## Data and Privacy

- Workbook reading occurs inside the browser.
- No Excel file is uploaded to a project server.
- Parsed rows remain in memory for the lifetime of the page.
- Refreshing or closing the tab clears the in-memory workbook.
- Theme choice is saved in browser `localStorage`.
- Onboarding completion is saved in browser `localStorage`.
- Search, status filter, chart state, and pagination are not stored permanently.

The page loads SheetJS and Google Fonts from external CDNs. Network blocking or ad-blocking may affect those dependencies, but field workbook contents are not sent through the dashboard backend.

Use organization-approved handling procedures for sensitive NIC or field activity data.

---

## Browser and Accessibility

### Recommended browsers

- Microsoft Edge
- Google Chrome
- Mozilla Firefox
- Safari

Older browsers that do not support `Array.prototype.at`, `color-mix()`, `conic-gradient`, `CSS masks`, or modern JavaScript may display charts or styling incorrectly.

### Built-in accessibility features

- Semantic HTML sections and article elements
- Visible button and control labels
- ARIA labels for charts and upload controls
- Keyboard activation for the upload zone
- Live loading and toast regions
- `prefers-reduced-motion` support
- Visible selected and active states for chart controls

Accessibility can be improved further with table captions, explicit chart summaries, focus trapping in dialogs, and stronger keyboard announcements.

---

## Problems and Solutions

| Problem | Solution implemented |
|---|---|
| Raw Excel values may vary in formatting | Normalize whitespace/case and convert numeric strings safely |
| Workbook may contain several worksheets | Score worksheets from expected headers and choose the strongest match |
| Summary sheets may appear before the data sheet | Search all sheets instead of always using the first sheet |
| Header spacing/case differs by workbook | Exact normalized matching plus partial fallback matching |
| Status text is inconsistent | Group status values into Completed, In Progress, Pending, and Other |
| Category data may contain many values | Show the top eight in bar charts and group remaining categories in the donut |
| Dates may exist in several formats | Support Excel Date objects, serial dates, and common text date formats |
| Long date ranges make charts unreadable | Switch timeline grouping from weekly to monthly after 90 days |
| A large workbook is expensive to display | Paginate the details table at ten rows |
| Replacing data may happen accidentally | Require confirmation before replacing an already loaded workbook |
| Users need a printable view | Provide a browser print/PDF action |
| Bright dashboards are difficult in low light | Add persistent light/dark themes |
| Workbook data should remain private | Use client-side parsing and no database or upload endpoint |
| Users may not understand the dashboard | Include a guided onboarding tour and in-context labels |

---

## Known Limitations

- The dashboard is not an Excel file editor.
- Uploaded data is not persisted beyond the browser tab.
- No server-side authentication or role management is included.
- No data export has been implemented.
- Data is based on the uploaded workbook snapshot, not a live API.
- Numeric calculations depend on valid `Complaint Raised` and `Resolved` values.
- Status categories depend on recognizable words in status text.
- Category donut output consolidates categories beyond the top seven.
- Category bars show only the top eight categories.
- Excel formulas are not executed by the dashboard after upload.
- The workbook must use a recognizable header row as the first row of the selected worksheet.
- SheetJS and Google Fonts are loaded through CDNs, so offline/CDN-blocked use may vary.

---

## Troubleshooting

### “Workbook not recognized”

Confirm that the selected worksheet contains at least three of:

- `Sl. No.`
- `Issue Classification`
- `Problem Description`
- `Status`

Also verify that headers are on the first row.

### A worksheet is selected incorrectly

Give the intended data sheet more matching header names. Remove or rename misleading headers on unrelated sheets, or place the issue data in a separate clearly labeled sheet.

### File exceeds 25 MB

Remove unused workbook content, images, hidden sheets, or unrelated data and retry. The dashboard also processes only the selected highest-scoring sheet.

### Numbers show as zero

Check that `Complaint Raised` and `Resolved` contain plain numeric values or comma-separated text values rather than formula/display-only formatting.

### Timeline is empty

Check the `Date` column for valid date values. Unsupported date strings will not create timeline points.

### Status count is unexpectedly in Other

The status is not recognized as containing `completed`, `progress`, or `pending`. Standardize status labels or use an exact term containing one of those words.

### Fonts or SheetJS do not load

Check the network, firewall, proxy, or content-security policy. The application requires access to:

- `cdnjs.cloudflare.com`
- `fonts.googleapis.com`
- `fonts.gstatic.com`

### Page refresh clears the workbook

This is intentional. Data remains in memory only and must be uploaded again after a page refresh.

---

## Roadmap

Potential improvements for future releases:

- Export filtered issue records to CSV or Excel
- Optional data persistence in local browser storage
- Server-side/API integration
- Authentication and role-based access
- Configurable workbook field mapping
- Data validation and issue-reporting summary
- Multiple workbook comparison
- Site/device-level filtering
- Custom date-range controls
- Exportable chart images
- Improved automated tests
- Configurable status and category rules

---

## Contributing

Contributions should preserve the project’s simple static architecture unless a feature explicitly requires otherwise.

Before submitting a change:

1. Test workbook upload with `.xlsx` and `.xls` files.
2. Verify KPI calculations and status grouping.
3. Test both light and dark themes.
4. Test desktop and mobile layouts.
5. Verify keyboard interaction and error states.
6. Confirm that no workbook values are written to external services.

Keep code changes focused and avoid introducing a framework or build dependency unless it provides a clear project-wide benefit.

---

## Acknowledgements

- **NIC installation field teams** - for providing operational issue data and workflow requirements
- **SheetJS** - for browser-side Excel workbook parsing
- **Google Fonts** - for DM Sans and Space Grotesk
- **GitHub Pages and static hosting ecosystems** - for enabling straightforward deployment
