# lead-desk
A small lead generation tool that runs in a single HTML file. Capture a lead, see its score straight away, and move it through a simple sales pipeline. There is nothing to install and no server to run.

## Getting started

1. Open [the live Lead Desk](https://curwin11.github.io/lead-desk/) in a modern browser.
2. Alternatively, save `lead-desk.html` anywhere on your computer.
3. Add your first lead using the form on the left.

## Features

- **Lead capture form** with name, email, phone, company, monthly budget (ZAR), buying timeline and lead source.
- **Automatic scoring** out of 100, labelled hot, warm or cold.
- **Pipeline stages**: New, Contacted, Qualified, Won, Lost.
- **Search and filter** by name, email, company or temperature.
- **Summary counts** for total, hot, open and won leads.
- **CSV export** through the Copy CSV button, ready to paste into a spreadsheet.
- **Light and dark mode** that follows your device setting.

## How scoring works

Each lead's score is the sum of the points below, capped at 100.

| Factor | Answer | Points |
| --- | --- | --- |
| Monthly budget | Under R5,000 | 0 |
| | R5,000 – R20,000 | 15 |
| | R20,000 – R50,000 | 25 |
| | Over R50,000 | 35 |
| Ready to buy | Now | 30 |
| | Within 3 months | 20 |
| | Just looking | 5 |
| Source | Referral | 20 |
| | Website | 10 |
| | Social media | 5 |
| | Other | 0 |
| Phone number given | Yes | 10 |
| Company given | Yes | 5 |

Temperature labels: **hot** is 60 and above, **warm** is 35 to 59, and **cold** is below 35.

## Where your data is stored

Leads are saved in your browser's `localStorage` under the key `lead-desk-v1`. This means:

- Data stays on your device and is not sent anywhere.
- Data is tied to one browser on one device. Clearing site data deletes your leads.
- Use **Copy CSV** regularly if you want a backup.

## Customising

Everything lives in `lead-desk.html`, in three parts: HTML for the layout, a `<style>` block for the look, and a `<script>` block for the behaviour. `index.html` is the copy used for GitHub Pages.

- **Change the scoring**: edit the `value` attributes on the budget, timeline and source `<option>` tags, and the `+ 10` / `+ 5` bonuses in the submit handler. Change `temp()` to move the hot and warm thresholds.
- **Change the pipeline stages**: edit the `STATUSES` array.
- **Change the colours**: edit the CSS variables at the top of the `<style>` block, including the dark mode set.
- **Add a field**: add an input to the form, include it when the lead object is created, show it in `render()`, and add it to the CSV header and rows.

## Limitations

- Single user and single device. There is no login and no shared database.
- No email or CRM integration yet.
- Leads cannot be edited after they are added, only moved between stages or deleted.

## Ideas for next steps

- Connect the form to a backend so leads are stored centrally.
- Send new leads to an email address or a CRM.
- Add notes and follow-up dates to each lead.
- Add an edit option for existing leads.
- Embed the capture form on a website.
