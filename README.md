# MedSpa Profit & Retention Analyst

A one-page analyst for a Gauteng aesthetic clinic group. It reads three CSV exports — ad spend, the inquiry log and the bookings with revenue and consumables — and answers four questions with figures computed from those files only:

1. Which channel actually drove repeat clients and retail sales, not just R199 promo clicks?
2. How many WhatsApp and Instagram DM inquiries never became a paid booking, by branch?
3. How does margin after consumables compare for promos, singles and packages across branches?
4. What is missing or unattributed before cutting the TikTok budget?

Built from the "Industry 1: Aesthetic Clinics & Med Spas" spec in the Gauteng Outreach Pack.

## Running it

Open `index.html`. One self-contained file: no build step, no dependencies, no network calls, no sign-in. The built-in sample (90 days, three branches, fictional and clearly labelled) loads first; "Load your own exports" reads your three CSVs in the browser and never uploads them.

## Expected columns

`marketing_spend.csv`: date, branch, channel, campaign_name, spend_zar
`inquiries.csv`: inquiry_id, date, branch, channel, campaign_name, intake_method, service_requested, converted_to_booking
`appointments_revenue.csv`: booking_id, inquiry_id, client_id, visit_date, branch, service_category, treatment_name, is_promo, booking_source, revenue_zar, consumables_cost_zar, retail_upsell_zar, rebooked_within_60d

Column names are matched loosely (case, spaces and underscores ignored, a few aliases accepted). A file missing a required column is rejected with the column named.

## Rules the page follows

- Margin after consumables = revenue − consumables per booking. Not clinic profit: therapist time, rent and card fees are not in these exports.
- Bookings without a consumables cost are excluded from margin and counted in Data checks.
- Bookings are attributed to a channel through the inquiry that produced them. A booking with no inquiry is a walk-in and is never used in channel return.
- 60-day rebooking is measured only on bookings whose visit is at least 60 days before the last record date.
- Inquiries are split into mature (over 30 days), the 14 to 30 day band the spec leaves undefined, and recent (under 14 days).
- Where a figure cannot be computed, the page names the missing field instead of estimating one.

## Note on the spec

The spec asks "how much revenue is leaking from unconverted WhatsApp and Instagram DM inquiries", but its `inquiries.csv` carries no value per inquiry — only bookings carry revenue. The page counts the lost conversations per branch and shows what a booked DM is actually worth there as a benchmark, rather than multiplying an average into a loss figure. It also leaves the 14–30 day band unclassified between "mature over 30 days" and "recent under 14 days"; the page reports that band separately.
