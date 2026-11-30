# Tanzanite Planner

An office planner for Tanzanite Accounting & Payroll Services. It runs on one shared device, so it has no personal accounts.

## What it does

The planner has four tabs:

- **Calendar:** book leave, add client meetings and staff functions, and log flexible hours. Birthdays (cake icon with initials) and South African public holidays appear on the calendar. SARS reminders appear at the top.
- **Staff:** a register of staff with contact details, birthday, start date and years of service.
- **Clients:** a register of clients with contact details and services. Tick VAT or provisional tax to get a reminder 7 days before each SARS due date.
- **History:** attendance for one staff member or the whole team, by week, month or year. It includes leave and flexible hours.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styles and code in one file |
| `assets/gem.png` | The gemstone used on the welcome screen and as the browser icon |
| `assets/word.png` | The Tanzanite wordmark used on the welcome screen |
| `assets/logo.png` | The full logo used in the header |

## Where the data is saved

The app saves everything in the browser's local storage on the device it runs on. This means:

- Entries made on one device do not appear on another device.
- Clearing the browser's history or site data on that device deletes the entries.
- Use the same browser on the same device every day.

### Back up and restore

At the bottom of every tab there are two buttons:

- **Back up data** saves all entries to a file named `tanzanite-planner-backup-<date>.json` in the device's downloads folder. Keep a copy somewhere safe, such as a shared drive. The app reminds you when the last backup is more than 7 days old.
- **Restore from backup** loads a backup file. It shows what the file contains and asks you to confirm, because it replaces everything currently in the planner on that device.

Use these buttons to recover lost data or to move the planner to a new device.

## Publishing with GitHub Pages

1. In the repository on GitHub, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then select **Save**.
4. After a minute or two, the planner is available at `https://wesleyandersonza.github.io/tanzanite-planner/`.

## SARS due dates used for reminders

- **VAT201:** eFiling returns are due on the last business day of the month after the VAT period ends. Manual returns are due on the 25th of that month.
- **Provisional tax (IRP6):** the first payment is due at the end of month 6 of the year of assessment, and the second at the end of the financial year. The voluntary third payment is due 7 months after a February year-end, or 6 months after any other year-end.
- If a due date falls on a weekend or public holiday, the reminder uses the last business day before it.

Check these dates against the official SARS tax calendar each year. SARS sometimes announces special dates, for example around December.
