# Praca — Job Search & Application Manager for Poland

Praca is a local job-search website. It collects job listings from Just Join IT, No Fluff Jobs, Pracuj.pl and OLX Praca, sorts them into categories, and estimates the required Polish and English levels. Data is stored locally in SQLite (`jobs.db`).

Praca also helps you manage applications, work with multiple CVs, match vacancies against your skills, and receive Telegram or email notifications for new jobs and application reminders.

![Job list with filters](docs/screenshots/main.png)

*Screenshots show demo mode with sample jobs.*

## Quick start

With Python 3.10+ installed on Windows:

```bat
run.bat --demo
```

Then open [http://127.0.0.1:5050](http://127.0.0.1:5050) and create an account.

## Screenshots

### Sign in

![Sign in](docs/screenshots/login.png)

### User menu

![User menu](docs/screenshots/menu.png)

### CV manager

![CV manager](docs/screenshots/cv.png)

### CV editor

![CV editor](docs/screenshots/cv-editor.png)

### Administrator panel

![Administrator panel](docs/screenshots/admin.png)

### Applications board

![Applications board](docs/screenshots/board.png)

### Statistics

![Statistics](docs/screenshots/statistics.png)

### Mobile layout

<p align="center">
  <img src="docs/screenshots/mobile.png" width="300" alt="Mobile layout">
</p>

## Features

- **Multi-source job search:** Just Join IT, No Fluff Jobs, Pracuj.pl and OLX Praca.
- **Job categorization:** categories based on Polish and English keywords in job titles.
- **Language detection:** heuristic estimates for required Polish and English levels, plus the language of the job ad.
- **Salary normalization:** converts hourly, daily and yearly amounts to estimated monthly PLN.
- **Schedule detection:** full-time, part-time, night shifts, shift work, 12-hour shifts, weekends and flexible schedules.
- **Contract detection:** employment contract, B2B, contract of mandate, contract for specific work and temporary agency work.
- **Full job descriptions:** fetches job pages to improve language, schedule and contract detection.
- **CV manager (beta):** upload and manage multiple resumes, extract skills, edit a CV profile and print it to PDF.
- **CV matching:** compare job requirements with CV skills, including Polish word forms and synonyms.
- **Application tracking:** favorites, application statuses, notes, hidden jobs and follow-up reminders.
- **Cover letters:** generate an editable Polish or English letter based on a job and the selected CV.
- **Application board:** organize applications by status using a draggable board.
- **Telegram notifications:** receive new jobs from saved searches.
- **Email notifications:** receive matching jobs and application reminders after email and SMTP setup.
- **Automatic job collection:** schedule scraping every 3, 6, 12 or 24 hours.
- **Multiple accounts:** personal settings, CVs, saved searches and application data are separated by account.
- **Statistics:** application counts by status, CV, job site and week.
- **Duplicate handling:** listings with the same title, company and city are shown once.
- **CSV export:** download the job list, including statuses and notes.
- **Interface:** English, Polish and Russian, light and dark themes, desktop and mobile layouts.
- **Windows desktop build:** package the application as a standalone Windows app.

## Contents

- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Run on Windows](#run-on-windows)
- [Mobile access](#mobile-access-on-the-same-network)
- [Job sources and scraping](#job-sources-and-scraping)
- [Full job descriptions](#full-job-descriptions)
- [Categories and filters](#categories-and-filters)
- [Salary and schedule](#salary-and-schedule)
- [Language and contract detection](#language-and-contract-detection)
- [CV manager and matching](#cv-manager-and-cv-matching)
- [Application tracking](#application-tracking)
- [Saved searches and Telegram](#saved-searches-and-telegram)
- [Email notifications](#email-notifications)
- [Accounts, backups and data](#accounts-backups-and-data)
- [Windows desktop application](#windows-desktop-application-exe)
- [Project structure](#project-structure)
- [Tests](#tests)
- [Limitations and security](#limitations-and-security)
- [Troubleshooting](#troubleshooting)

## Requirements

- Windows.
- Python 3.10 or later.
- Internet access to collect job listings.
- `curl_cffi` for the OLX Praca scraper.
- Microsoft Edge or Google Chrome for the Windows desktop application.

## Run on Windows

Open a terminal in the project directory.

### 1. Create a virtual environment

```bat
python -m venv venv
venv\Scripts\activate
```

### 2. Install dependencies

```bat
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The OLX Praca scraper requires an additional library:

```bat
pip install curl_cffi
```

Without `curl_cffi`, OLX may respond with HTTP 403. The `run.bat` script installs this dependency automatically.

### 3. Start in demo mode

```bat
python app.py --demo
```

Demo mode adds sample jobs so you can explore the interface without first collecting listings from the job sites.

### 4. Start the application

```bat
python app.py
```

Open [http://127.0.0.1:5050](http://127.0.0.1:5050), sign in or create an account, and click **Update jobs**.

To use a different port, pass it with `--port`:

```bat
python app.py --port 5055
```

You can also run `run.bat` to set up the environment and start the application.

## Mobile access on the same network

The interface is responsive. On narrow screens, filters move into a drawer opened from the header. The drawer shows the number of active filters; apply selected filters with the **Search** button. A quick-search field and a horizontally scrollable category strip are available above the job list.

To access Praca from a phone or another device on the same Wi-Fi network, start the app with:

```bat
python app.py --host 0.0.0.0
```

Then open `http://<computer-IP>:5050` on the other device.

Anyone on the same network may be able to access the application. Do not enable this on public networks unless you have configured appropriate access protection.

## Job sources and scraping

Praca collects listings from:

- [Just Join IT](https://justjoin.it/)
- [No Fluff Jobs](https://nofluffjobs.com/)
- [Pracuj.pl](https://www.pracuj.pl/)
- [OLX Praca](https://www.olx.pl/praca/)

Each website has its own scraper in the `scrapers/` directory. Each scraper returns `Job` objects. A failure in one scraper should not stop the others.

The scraping depth is selected in the web interface. The scraping report shows the status of each source, including whether a site failed to respond or returned zero jobs.

The **Only fresh** filter shows jobs that the scraper has seen on the site within the last 14 days (`last_seen`). This is the last time the scraper observed the listing, not necessarily the employer's original publication date.

## Full job descriptions

Job-site search results usually provide only a title and a short teaser. Language requirements, schedules and contract types are often described in the full job text.

When full-text loading is enabled, `details.py` opens job pages and refines:
- required Polish and English levels;
- the language of the job advertisement;
- work schedule;
- contract type.

The loader uses two threads with pauses between requests. The maximum number of pages processed per run depends on the selected scraping depth:

| Scraping depth | Maximum full texts per run |
|---:|---:|
| 1 page | 200 |
| 3 pages | 450 |
| 10 pages | 1,500 |
| 50 pages | up to 5,000 |

The **Only load missing texts** button continues processing jobs whose full text has not yet been loaded successfully. If a page cannot be loaded because of HTTP 403 or another block, the reason is shown in the report.

## Categories and filters

`categorizer.py` assigns categories using Polish and English keywords in job titles. Edit the `CATEGORIES` list to customize the keywords and categories.

The application also provides filters for job attributes and personal application data. Active filters are displayed as chips above the job list; click a chip to remove that filter.

During scraping, the page checks progress through the `/status` endpoint instead of reloading every four seconds. The job list refreshes once the scraping process finishes.

## Salary and schedule

### Salary

`salary.py` converts salary amounts to estimated monthly PLN:

- hourly rate × 168 (8 hours × 21 working days);
- daily rate × 21;
- yearly amount ÷ 12.

Exchange rates for EUR, USD, GBP and CHF are approximate. Adjust the `RATES` values in `salary.py` if needed.

If a job does not include a salary, or the amount cannot be parsed, it will not appear when a salary filter is applied. Monthly conversions are estimates for comparison, not a calculation of take-home pay.

### Schedule

`shifts.py` looks for schedule hints in job text, including:

- full-time;
- part-time;
- night shifts;
- shift work;
- 12-hour shifts;
- weekends;
- flexible schedules.

If a job does not describe its schedule, it will not be classified by the corresponding schedule filter.

## Language and contract detection

### Language level

`language.py` uses text-based heuristics to estimate language requirements:

- `0` — the language is not required;
- `1` — basic level, approximately A1–B1;
- `2` — B2 or above, fluent proficiency, or similar wording.

Examples include phrases such as `biegła` and `no Polish required`. These are heuristic estimates, not standardized assessments. Full job descriptions generally provide more information than short teasers.

### Contract type

`contracts.py` detects contract types from job text:

- employment contract (`umowa o pracę`);
- B2B;
- contract of mandate (`umowa zlecenie`);
- contract for specific work (`umowa o dzieło`);
- temporary work through an agency (`praca tymczasowa`).

Multiple contract types can be selected in the filter; they are combined with OR logic. The detected type is shown on the job card and included in CSV exports.

As with language and schedule detection, contract detection is more accurate when full job descriptions are loaded. Edit the `PATTERNS` list in `contracts.py` to customize the matching rules.

## CV manager and CV matching

The **My CV** panel is available in the sidebar. This feature is currently in beta.

### Uploading and managing CVs

You can upload up to 10 files, each up to 5 MB. Supported formats:

- PDF
- DOCX
- ODT
- DOC
- RTF
- TXT

Drag a file into the upload area or select it from your computer. CV files are stored in `jobs.db`. You can download or delete them from the interface. Files are not opened directly in the browser.

Each file has a menu with options to preview a PDF, rename the file, assign a language tag (PL/EN/DE/UA/RU), or delete it.

The star marks the primary CV. The first uploaded file becomes the primary CV automatically.

### CV editor

The **CV editor** can create or edit a CV profile and print it to PDF. Skills can be extracted from an uploaded file. You can also maintain your own skills dictionary.

### Matching jobs against multiple CVs

Each CV has its own set of skills. For uploaded files, skills are extracted from the document text when the file is added.

In the **Advanced** filters, choose which CV to use for matching:
- the primary CV;
- another individual CV;
- all CVs together.

The default is the primary CV.

CV matching accounts for Polish word forms and synonyms. For example, the synonym list can match `sprzedaż` with `sales`. The `SYNONYMS` list is maintained in `cvprofile.py`.

The results show matching skills and skills missing from the selected CV. Use the **Matches my CV** filter to narrow the job list.

## Application tracking

Each job can have a personal status:

**Applied → Interview → Offer → Rejected**

You can also:
- add a job to favorites;
- hide a job and undo that action;
- add a note in the job's details;
- record which CV was used for the application;
- record the application date;
- set a reminder for 3, 7 or 14 days later.

When you set a job's status to **Applied**, the application date and primary CV are filled in automatically.

Overdue reminders are shown above the job list in **Reminders for today** and are available through the **Time to remind** filter.

The application board groups jobs into columns by status. Cards can be dragged between columns. On mobile, a dropdown list is used instead.

The **My applications** filter group includes favorites, status and hidden-job filters. Statuses and notes are included in CSV exports.

**Clear database** does not delete jobs that are favorited, have a status, or contain a note.

## Saved searches and Telegram

### Save a search

1. Set the filters you want, for example: warehouse jobs, no Polish required, through an agency.
2. Click **Save search** above the job list.
3. Use the notification toggle next to each saved search to enable or disable it.

Only jobs appearing after a search is saved are treated as new for that search.

### Automatic scraping

In the **Auto-search & Telegram** sidebar panel, choose how often to scrape jobs: every 3, 6, 12 or 24 hours.

Automatic scraping runs while the application is running (`python app.py` or `run.bat`). If the computer was off, the scheduled scrape will run after the next application start. The scheduler does not start when using `flask run`.

### Connect Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather).
2. Paste the bot token into the Praca settings.
3. Send the bot any message.
4. Click **Detect chat ID**. A test message will be sent.

After each manual or automatic scrape, Praca sends only new jobs matching enabled saved searches.

Telegram settings include:
- number of jobs per batch: 10, 20, 50, 100 or all (up to 200; default: 20);
- silent notifications;
- a **Show sample notification** button.

Long lists are split into multiple messages to respect Telegram's 4,096-character message limit. Jobs that do not fit are summarized in an "...and N more" line.

If Telegram returns an error, jobs are not lost. They will be sent during the next check. The error is shown in the scraping report and in the Telegram panel.

The Telegram token and SMTP password are stored in `jobs.db` in plain text. Do not publish or share this database. The **Disconnect Telegram** button removes the token and chat ID.

## Email notifications

Praca can send job notifications and application reminders by email. Email delivery requires an SMTP server configured by the administrator.

### Configure SMTP

1. Sign in with the administrator account.
2. Open **User menu → Users** and find the SMTP settings.
3. Enter the SMTP host, port, sender address and, if required, login credentials.
4. Select the connection mode supported by your provider: STARTTLS, SSL or no encryption.
5. Save the settings and use the test option to check delivery.

The default SMTP port is 587. Use the settings recommended by your email provider. Some providers require an app-specific password instead of the account password.

### Enable email for an account

1. Open your account settings.
2. Enter your email address and enable email notifications.
3. Confirm the address using the link sent by Praca.
4. Choose whether to receive new-job notifications and application reminders, and set the maximum number of jobs per email if that option is available.

An email address must be confirmed before Praca sends notifications to it. Changing the address resets its confirmation status. The application also uses email for account confirmation and password-reset links.

If email delivery fails, check the SMTP settings and the error shown in the administrator panel or notification report. The SMTP password is stored in `jobs.db` in plain text; protect the database and do not share it.

## Accounts, backups and data

Jobs and scraping are shared between accounts. The following data is separate for each account:

- filters and settings;
- Telegram configuration;
- saved searches;
- CV files and CV profile;
- personal job marks: favorites, status, notes, hidden state and reminders.

Personal job data is stored in the `user_jobs` table.

Data created before accounts were introduced is assigned to the first registered user.

The administrator is the `admin` account if it exists; otherwise, the first registered account is the administrator. The name is configured through `ADMIN_NAME` in `app.py`. The administrator can reset user passwords and clear the shared jobs database.

A user's backup, available from the user menu, contains that user's personal data, CV files, saved searches, settings and related job records. It does not contain account records, password hashes, session secrets, the shared SMTP settings or other users' data. It does include your own settings, such as the Telegram token and any API key you saved, so treat backup files as private.

### Back up and restore data

- Use **User menu → Backup** to download a SQLite backup file.
- Store the backup somewhere separate from the computer running Praca.
- To restore it, open the restore option in the user menu and select a previously downloaded Praca backup.
- Restoring replaces the current account's personal data with the data from the backup. Review the selected file before confirming.

The shared job database is not fully backed up as a general archive; the backup includes job records associated with that user's personal data. After restoring, the application may collect listings again to rebuild the shared job database.

### Password reset

The administrator can reset a user's password from **User menu → Users → Reset password**.

Alternatively, run this command from the project directory:

```bat
venv\Scripts\python reset_password.py USERNAME NEW_PASSWORD
```

The site password is stored as a hash. After five failed login attempts, login is blocked for five minutes. The password and session key are not included in the backup.

## Windows desktop application (.exe)

Install Python 3.10 or later and make sure **Add Python to PATH** is selected during installation.

Run:

```bat
build.bat
```

The finished application is created at:

```text
dist\Praca\Praca.exe
```

Copy the entire `dist\Praca` directory, not only the executable. Praca opens in its own window and requires Microsoft Edge or Google Chrome. Microsoft Edge is included with Windows 10 and 11.

The desktop application's database is stored at:

```text
%APPDATA%\Praca\jobs.db
```

To migrate an existing database, place `jobs.db` next to `Praca.exe` before the first launch.

Automatic scraping and notifications work while the desktop application is open. To run the desktop wrapper from source:

```bat
python desktop.py
```

## Configuration notes

Most application settings are managed through the web interface and stored in `jobs.db`. This includes account preferences, saved searches, Telegram settings and SMTP settings. Keep the database private: it contains personal application data and service credentials.

The administrator account is the first registered account unless an `admin` account already exists. The administrator can manage users and configure the shared SMTP server.

## Project structure

```text
job_finder/
├── app.py              # Flask application, pages, filters and scraping
├── database.py         # SQLite database and schema
├── scrapers/           # One scraper per job site
├── details.py          # Full job description loading
├── categorizer.py      # Job categories
├── language.py         # Language requirement heuristics
├── salary.py           # Salary parsing and monthly conversion
├── shifts.py           # Schedule detection
├── contracts.py        # Contract type detection
├── enrich.py           # Runs the detectors on each job
├── dedup.py            # Duplicate listing detection
├── i18n.py             # Interface translations (EN, PL, RU)
├── ics.py              # Reminder calendar files (.ics)
├── control.py          # Stop flag for scraping
├── queries.py          # SQL filters
├── cvprofile.py        # CV profile and skill matching
├── skills_dict.py      # Skills dictionary
├── notify.py           # Telegram notifications
├── mailer.py           # Email (SMTP): notifications and password reset
├── scheduler.py        # Automatic scraping scheduler
├── templates/          # HTML templates
├── static/             # CSS and static assets
├── tests/              # Automated checks (test_*.py, *_check.py) and saved scraper samples
├── demo.py             # Demo jobs
├── reset_password.py   # Password reset from the command line
├── check_salary.py     # Salary data diagnostics
├── docs/screenshots/   # Images used in this README
├── desktop.py          # Desktop application launcher
├── build.bat           # Windows application build
└── run.bat             # Environment setup and application launch
```

## Tests

Install pytest:

```bat
pip install pytest
```

Run the test suite:

```bat
pytest
```

The heuristic tests cover language, salary, schedule, categories and contract types.

Additional checks:

```bat
python tests/integration_check.py
python tests/filters_check.py
python tests/accounts_check.py
```

- `integration_check.py` tests the contract filter, saved searches, Telegram sending (using a fake server; real Telegram is not required) and the scheduler. It uses a temporary database.
- `filters_check.py` checks filters, sorting, pagination, filter chips and CSV output using a temporary database with known expected results.
- `accounts_check.py` checks registration, login, data separation between users, email confirmation and password reset. Emails are intercepted, so no network connection is required.

Scraper tests use saved website responses:

```bat
pytest tests/test_scrapers.py
```

To replace the sample files with real website responses (internet access required):

```bat
python tests/save_sample.py
```

If a website changes its format, the test for its scraper should fail. Check the corresponding file in `scrapers/`.

CV tests can be run with:

```bat
pytest tests/test_cv.py
```

## Limitations and security

- The scrapers rely on unofficial endpoints and website markup. Sites may change their formats, restrict request frequency or block automated requests, especially Pracuj.pl.
- Respect each website's terms of use and avoid scraping too frequently.
- If a scraper is marked as failed or returns zero jobs, check the error in the console and scraping report. The website may be temporarily unavailable or its format may have changed.
- Language, salary, schedule, category and contract detection are heuristic. Results may be incomplete or incorrect. Check the original job advertisement before applying.
- Exchange rates in `salary.py` are approximate.
- If a salary or schedule is not mentioned or cannot be detected, the job will not appear in the corresponding filter.
- CV matching is a search aid, not a guarantee that an applicant meets an employer's requirements.
- The Telegram token and SMTP password are stored in plain text in `jobs.db`. Do not publish or share the database. Keep backups in a secure location as well.
- When making the application available to other devices with `--host 0.0.0.0`, use a trusted network and enable the site's password protection. Do not expose the development server directly to the public internet.

## Troubleshooting

### OLX returns HTTP 403

Install `curl_cffi` in the project's virtual environment:

```bat
venv\Scripts\python -m pip install curl_cffi
```

Restart Praca afterwards.

### A scraper is marked as failed

Check the error in the console and in the scraping report. If the website changed its markup or endpoint, inspect the relevant scraper in `scrapers/`. A failure in one scraper should not stop the other sources.

### Language, schedule or contract information is missing

Enable **Load full texts** or use **Only load missing texts**. These details are often absent from short job teasers.

### Telegram notifications are not arriving

Check the bot token and chat ID. Make sure you have sent the bot at least one message, then use **Show sample notification** to test the connection. Check the scraping report and Telegram panel for errors.

### The application port is already in use

Stop the other process using the port, or start Praca on a different one:

```bat
python app.py --port 5055
```

The desktop application (`Praca.exe` / `desktop.py`) uses the fixed port 5057, so close any other copy of it before starting a new one.

---

Praca is a local tool for organizing a job search in Poland. It helps collect and review listings and track applications, but it cannot guarantee that every vacancy is collected or that automatically extracted job details are always accurate.
