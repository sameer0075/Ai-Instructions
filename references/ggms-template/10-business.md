# Checklist step 1, Your business: business identity and details

## Goal
Replace the template's sample business with the client's: name, logo, contact details, service area and online profiles. These show in the header, footer, Contact page, page titles, search results and structured data on every page. Do this first: other steps and pages read these values.

## Ask the client
| Fact | Notes |
|---|---|
| Business type | Solo agent, Team, Brokerage or Multi-office brokerage. Changes wording and which pages show |
| Business name and tagline | As it should appear on the site; the tagline is optional. A team or business name other than the brokerage's may fall under the broker's and the state's team-name rules: ask whether the broker has approved it, and keep the brokerage name and license line as the broker gives them |
| Logo, and a white logo for dark backgrounds | Their own files. Square site icon, at least 512 × 512 |
| Service area | The area they serve, as it finishes "homes for sale in ___" (for example "Pinellas County") |
| Phone, number for texts, email | Phone as it should be shown; the text number only if it receives texts |
| Office address and hours | One line each; hours optional |
| Languages the business works in | Optional |
| Social and review profile links | Facebook, Instagram, LinkedIn, YouTube, TikTok, X; Google reviews link, Google "ask for reviews" link, Zillow profile; Google Business Profile and Realtor.com profile links |
| Recognition | Optional awards with where they can be checked. Only real, current ones |
| Map | Optional: their Google Business Profile map embed (Google Maps → Share → Embed a map) |

## Where it lives
All on Site Settings screens, so use the browser (or give exact values to paste). Site Settings saves are live at once: show the values first and save only after approval (`04-approvals-and-live-saves.md`).

| Screen → tab | Field (label on screen) | Field name |
|---|---|---|
| Website → Branding | Business name, Tagline, Logo, Site icon | WordPress settings `title`, `description`, `site_logo`, `site_icon` (saved with the screen's Save changes) |
| Website → Branding | Logo for dark backgrounds | `logo_dark_scheme` |
| Business → Your business | Business type | `business_type` (`solo`, `team`, `brokerage`, `multi`) |
| Business → Your business | Service area | `service_area` |
| Business → Your business | Languages | `business_languages` (multi-select; type a language that isn't listed and press Enter) |
| Business → Contact | Phone, Email, Number for texts, Office address, Office hours | `business_phone`, `business_email`, `business_text_number`, `business_address`, `office_hours` |
| Business → Map | Google Business Profile map, Map location, Show the map in the footer | `gbp_map_embed`, `map_location`, `footer_map` |
| Business → Online profiles | Facebook … X | `social_facebook`, `social_instagram`, `social_linkedin`, `social_youtube`, `social_tiktok`, `social_x` |
| Business → Online profiles | Google reviews, Google review request link, Zillow reviews | `reviews_google_url`, `reviews_google_write_url`, `reviews_zillow_url` |
| Business → Online profiles → Other profiles | Google Business Profile, Realtor.com profile | `business_gbp_url`, `business_realtor_url` (for search data; not shown as buttons) |
| Business → Recognition | Item 1–6 name, logo, link | `recognition_N_name`, `recognition_N_logo`, `recognition_N_link`. The screen shows the filled items plus one empty item with a "+ Add item" link |
| Business → Sold homes | Headline, Saved search ID | `business_sold_heading`, `business_sold_saved_search_id` (see `20-crm-saved-searches.md`) |

## Fill
1. Branding: business name, tagline, logo, site icon. Save, then check the header shows the new logo.
2. Business type and service area.
3. Contact, then online profiles. Paste full `https://` addresses.
4. Map, recognition and sold homes only when the client has them.
5. **Rank Math Local SEO** (the business details in the site's structured data): Rank Math → Titles & Meta → Local SEO (`admin.php?page=rank-math-options-titles&view=local`) isn't linked to Business details, so the home page's RealEstateAgent schema stays without a phone, address and profile links until it's filled too. Copy the same confirmed name, phone, email, address, business hours and profile links there, as a live save (`01-rules.md` → "Off-limits even with approval" allows these local business details). Business → Contact shows a status line comparing the two; it should read as matching. Syncing them automatically is a GGMS request (2026-11-18).

## Rules
- Contact details exactly as the client gives them. Phone for texts only if it can receive texts.
- Recognition: only real awards the client can point to, with the link where people can check them.
- Don't change Website → Branding's colors note or anything on the Look, Header or Layout tabs in this step.

## Done when
- Business → Contact's Rank Math status line shows the phone, email and address match, and the home page's schema (view source or Rich Results Test) has them.
Checklist → Get ready to launch → "Step 1: Your business" shows 4 of 4 done: **Business name**, **Contact details** (phone, email, address), **Service area and business type**, **Logo and site icon**. Then open the Contact page signed out: name, phone, email and address match. The online profiles, map and recognition aren't Checklist rows; check them on the footer and Contact page.

## Samples
The template ships with `[Business Name]`, sample phone `(555) 555-0100`-style numbers, `example.com` emails and a sample logo. Replace every one; the Checklist flags any left.
