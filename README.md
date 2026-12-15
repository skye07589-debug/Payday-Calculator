# Payday Calculator

Estimate your take-home pay for each payday. Free, no sign-up, no server. Everything runs in your browser and what you type is saved only on your own device. It is an estimate: your payslip is the final word.

## How to use it

1. **Settings** (do this once): monthly basic pay (the hourly rate fills in), allowances, overtime %, night differential %, salary loan and its first and last deduction dates, and the date your payday pattern starts.
2. **Hours**: use the arrows at the top to pick a payday, then enter your regular hours (or shift start and end), night diff hours, overtime hours, PTO hours, days worked, bonus and any one-off deduction.
3. **Pay**: see the payslip breakdown (earnings, deductions, take-home), a chart of your next paydays, and your 13th month pay estimate.

## Holiday and rest day hours

Type only the hours you worked on each kind of day: rest day, regular holiday, special holiday, rest day + regular holiday, rest day + special holiday. The rate is automatic.

| Day type | First 8 hrs | Past 8 hrs |
|---|---|---|
| Rest day | 130% | 169% |
| Regular holiday | 200% | 260% |
| Special holiday | 130% | 169% |
| Rest day + regular holiday | 260% | 338% |
| Rest day + special holiday | 150% | 195% |

- Worked more than one day of the same type? Tap **+ day** and type each day's hours (**− day** removes the last one). The 8-hour split is per day.
- **Night hours among these** adds night differential on those hours.
- **Regular holiday not worked** takes a number of days, paid 8 hours each.
- Leave these hours out of Regular hours and Night diff hours, or they count twice.
- These are the standard DOLE rates. They have not yet been checked against Concentrix payslips, so compare your first payslip with a holiday or rest day on it.

## PTO

PTO hours are paid at your hourly rate. PTO days count in **Days worked**, because allowances are paid on them. Example: 10-day pay period with 2 PTO days = 64 regular hours, 16 PTO hours, 10 days worked.

## Import payslips

On the Hours tab choose **Choose payslip PDFs**, check the screen, then Save. PDFs are read on your device, names and ID numbers are never read, and nothing is uploaded. Works with the Concentrix payslip layout only. A payslip with a 13th month line sets your 13th month and restarts the count for the next one.

## What is deducted

SSS 5% of that payday's gross, rounded to the nearest 500 (5,000 to 35,000), every payday. PhilHealth 2.5% of basic pay on the first payday of the month. Pag-IBIG 2% up to 200 a month (first payday of the month, the second pays the rest). Salary loan between its dates. Withholding tax is a rough yearly estimate. Rules are for 2026.

## Install as an app

Open the page on your phone, then use the browser menu and choose Add to Home Screen. After one visit it also opens offline; when you are online it loads the newest version.

## Privacy

No account, no tracking, nothing sent anywhere. Use **Reset all values** to clear what is saved on your device.

## Files

`index.html` (the whole calculator), `manifest.webmanifest`, `sw.js` (offline support), `icon-192.png`, `icon-512.png`. To update the site, upload new versions over these files.

## For maintainers

The whole calculator is one HTML file. All pay maths is in `pay(i)`, holiday and rest day rates are in `RATE`, and the file header lists where to change things.
