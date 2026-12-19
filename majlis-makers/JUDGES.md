# Majlis & Makers: notes for the judges

Tatweer Hackathon 2026, Edition 2 · Track 2: Community ("From visitors to opportunity")

- **Live site:** https://pythonti.github.io/Majlis-and-Makers/majlis-makers/
- **Code:** `index.html` (the whole site) and `request-log.gs` (the Google Sheet request log). Full feature list: `README.md`.
- **Screenshots:** the `screenshots` folder (listed below).
- **Contact:** majlismakers@gmail.com

---

## 1. Try it in 5 minutes

Open the live site, or open `index.html` in any browser. Nothing needs installing.

1. **Home:** switch between English and Arabic with the language button in the header. The whole site, including prices, dates and WhatsApp messages, changes language, and Arabic reads right to left. Switch to dark mode to see the night scene.
2. **Workshops:** press **Book** on any workshop. Pick a day on the calendar and a time, add your name and a phone number, then press **Send booking on WhatsApp**. WhatsApp opens with the booking written out, addressed to that workshop's number.
3. **Gift boxes:** choose the **National Day box** preset, then type **50** as the number of boxes. The total is AED 8,808, and the "Where the money goes" table shows AED 5,919 (67%) to the cultivator families and AED 2,014 (23%) to the youth co-op.
4. **Retreats:** pick a package and a group size to see the estimate, then try a group that is too small or too large.
5. **Survey** and **Our team** (feedback form): both send to WhatsApp the same way.

**Please note:** the forms are live. Pressing a send button opens a real WhatsApp chat with our team's number and saves a row to our team's Google Sheet. Write "TEST" in a name or note field so we know it was you. No WhatsApp message is sent unless you also press send inside WhatsApp.

---

## 2. What is real, and what is sample data

**Working now**

- The website: 7 pages, English and Arabic, light and dark mode, on phones, tablets and computers.
- All 5 forms (workshop booking, gift box quote, retreat enquiry, survey, feedback). Each one opens a real WhatsApp chat with a ready-written message, sent to that service's own number.
- The request log: a Google Apps Script web app (`request-log.gs`) is deployed and connected. Every form that passes its checks saves a row to a shared Google Sheet.
- The booking calendar: the real Liwa Festival dates (11 December 2026 to 2 January 2027), in UAE time. Days and sessions that have passed can't be booked.
- The gift box and retreat calculators: prices, discounts, delivery, lead times and the payout split all update live.
- Phone number checks for 73 countries.

**Sample data**

- The 7 cultivator profiles (names, towns and stories) are samples for the pilot. We will replace them with real families once they confirm their details and agree to be shown.
- All prices, packages and gift box items are sample figures.
- The portraits are drawings, faceless on purpose. The workshop and retreat photos are free-to-use pictures of the crafts and places, not photos of the cultivators.

**Not built**

- No online payment and no user accounts.
- No automatic confirmation: bookings and quotes are confirmed by hand in the WhatsApp chat.

---

## 3. Hardware

This project has no hardware. It is a website, and the screenshots below show it working.

---

## 4. How it works

### How data flows

```
  Visitor, on a phone or computer
          |
          v
  index.html  (pages, data, forms and calculators, all in one file)
          |
          |  visitor presses Send, and the form passes its checks
          |
          +------------------------------+
          |                              |
          v                              v
  WhatsApp chat                   Google Apps Script web app
  api.whatsapp.com/send link,     (request-log.gs)
  message already written,        a copy of the request is posted
  in the visitor's language,      in the background; it never
  to that service's own number    holds up WhatsApp
          |                              |
          v                              v
  Visitor presses send in         Google Sheet, one tab per form:
  WhatsApp; the cultivator or     Bookings | Gift box quotes |
  team replies and confirms       Retreat enquiries | Survey | Feedback
  by hand                         The team sets each row's Status:
                                  New > Replied > Confirmed > Done / No reply
```

### Where each service's messages go

| Service | WhatsApp number |
|---|---|
| Workshops: Sadu, coffee, pottery | +971 55 633 6421 |
| Workshops: khoos, talli, luqaimat | +971 56 965 0272 |
| Gift boxes | +971 56 182 8142 |
| Team retreats | +971 56 840 2757 |
| Survey and feedback | +971 50 677 0925 |

### How the data is structured

**In the site.** Small lists at the top of the script in `index.html`; every page is built from them. Each entry has an English and an Arabic version.

| List | Holds |
|---|---|
| `WA` | the five WhatsApp numbers, one per service |
| `M` | the 7 cultivators: name, town, craft, story, portrait |
| `W` | the 6 workshops: cultivator, price, length, group limit, youngest age, level, which number gets bookings |
| `C` | the 8 gift box items: maker and price |
| `PRE` | the gift box presets: National Day, Ramadan, Coffee lovers |
| `R` | the 3 retreat packages: length, group size, price, what's included |
| `DAYS` | the festival days that can be booked |
| `TELC` | 73 countries: dialling code, number lengths, flag |
| `TEAM` | the five team members and their roles |
| `EN`, `AR` | the English and Arabic text |

**What a form sends to the log.** One small JSON message:

```
{ "type": "booking",              booking, quote, retreat, survey or feedback
  "to": "+971 55 633 6421",       the WhatsApp number it went to
  "lang": "en",                   the site language
  "fields": { "Workshop": "...", "Day": "...", "Time": "...", "People": "...", ... } }
```

**In the Google Sheet.** Each tab has the columns: Received, Status, then one column per form field, then Sent to WhatsApp and Language. If a form gains a field, the script adds the column itself.

**In the visitor's browser.** Only two settings are stored: the language (`mm-lang`) and the theme (`mm-theme`). The site keeps no personal data in the browser.

---

## 5. Technical notes

### What it is built with

- **One HTML file** (`index.html`, about 130 KB) with its own styles and script: plain HTML, CSS and JavaScript. No server, database, framework or build step.
- **Pages without reloads:** each tab is a link such as `#workshops` or `#gifts`. The script shows that page and hides the others, so the browser's back button works and any page can be shared.
- **Bilingual:** every piece of page text has a `data-t` key with its Arabic under the same key in `AR`. Messages built by the script come from `EN` or `AR`. The Arabic site switches to right to left and mirrors the hero scene.
- **Drawings in code:** the icons, portraits and the camp scene on the home page are inline SVG, so they stay sharp on any screen and follow light and dark mode.

### WhatsApp messages

- Each form checks its required fields, then builds a labelled message with emoji and the visitor's answers in bold (WhatsApp shows `*text*` in bold).
- The message opens in an `https://api.whatsapp.com/send?phone=...&text=...` link. We don't use `wa.me` links, because their redirect turns emoji into question marks in some WhatsApp apps.
- If WhatsApp doesn't open, the message appears in a box with a **Copy message** button and the number to send it to.

### The request log (`request-log.gs`)

- The site posts the JSON above with `fetch` in `no-cors` mode and `keepalive`, without waiting for an answer, so a slow or failed save never stops the WhatsApp message. The same request is saved only once, even if the visitor presses send twice.
- The script finds the tab for the form type, adds any missing column headings, and appends the row. A lock stops two requests arriving at once from overwriting each other.
- Every value is trimmed to 2,000 characters. Values that start with `=`, `+`, `-` or `@` get a leading apostrophe, so nothing a visitor types can run as a spreadsheet formula.
- The Status column is a dropdown: New, Replied, Confirmed, Done, No reply.

### Gift box pricing

- Price per box = the chosen items + AED 25 (box, packing and quality check) + extras (logo card AED 3, Sadu ribbon AED 5, name tag AED 4).
- Volume discount: 5% from 50 boxes, 10% from 150, 15% from 300.
- Delivery: free from 100 boxes, otherwise AED 20. Fast delivery: AED 10 a box, AED 6 to the cultivators and AED 4 to the co-op for the extra hours.
- Where the money goes:
  - **Cultivators:** 80% of every item's price, plus their work on the Sadu ribbon.
  - **Youth co-op:** 20% of the item prices plus AED 10 a box for packing and quality checks, plus their part of the logo card and all of the name tag.
  - **Materials and delivery:** AED 15 a box for the box itself, the material for the logo card and ribbon, and delivery.

### Booking

- Sessions at 4 pm, 6 pm and 8 pm every day, plus 10 am on Saturdays and Sundays.
- The calendar works in UAE time wherever the visitor is: on the day itself, only sessions that haven't started are offered. After the festival the calendar shows that workshops have ended and the booking can't be sent.
- The number of people stops at the workshop's group limit.

### Phone numbers

- A country picker with flags (73 countries, starting with the UAE and the Gulf). The number box keeps digits only and checks the length for that country. A leading 0, or a pasted +971 or 00971, is tidied up automatically.

### Accessibility

- Works with a keyboard, with visible focus outlines. Forms are labelled and screen readers announce errors.
- Text colours in light mode meet WCAG AA contrast. Animation stops for visitors who turn on reduced motion.

### How to run it

1. Download the project folder (or clone the repository).
2. Open `index.html` in any modern browser. That's all: the forms, calculators and WhatsApp links all work from the file.

To publish it, upload the folder to any static host, such as GitHub Pages or Netlify.

To set up your own request log, follow "Request log" in `README.md` (about 10 minutes): paste `request-log.gs` into a Google Sheet's Apps Script editor, deploy it as a web app, and put its URL in `LOG_URL` in `index.html`.

---

## 6. What is new, and where to see it

| What is new | Where to see it |
|---|---|
| **WhatsApp is the back end.** Families answer bookings in an app they already use, so there is nothing new for them to learn, and no app for visitors to install. | Send any form. |
| **No middlemen.** Each service has its own number, so a booking goes straight to the people who run that workshop. | The line under each send button, and the footer. |
| **The payout is visible.** Every gift box quote shows, live, how much goes to the cultivator families, the youth co-op, and materials. | Gift boxes, "Where the money goes". |
| **One festival season becomes a year of work.** Workshops in December and January, company gift boxes all year, retreats from February to November. | Home, "The year at a glance". |
| **A shared team inbox with no server.** Five phones, one Google Sheet with a Status column, running free on Google Apps Script. | `request-log.gs`, and section 4 above. |
| **Fully bilingual.** Not only the page: prices, dates, country names, errors and the WhatsApp messages themselves are in the visitor's language. | The language button on any page. |
| **A hand-drawn, interactive Al Dhafra camp.** The tent door opens, the dallah pours coffee, coconuts fall, and the stars come out in dark mode. | Home. |
| **Free to run.** One file on a free static host, plus a free Google Sheet. | Section 5. |

---

## 7. Screenshots

All in the `screenshots` folder:

| File | Shows |
|---|---|
| `01-home.png` | Home page on a computer, by day |
| `02-home-night.png` | Home page in dark mode |
| `03-phone-arabic.png` | Home page on a phone, in Arabic |
| `04-workshops.png` | The six workshops |
| `05-booking-whatsapp-message.png` | A filled-in workshop booking on a phone, with the WhatsApp message it builds |
| `06-gift-box.png` | Gift box builder: 50 National Day boxes, AED 8,808, with where the money goes |
| `07-retreats.png` | The three retreat packages |
| `08-cultivators.png` | Cultivator profiles, with the footer and its WhatsApp numbers |
| `09-booking-calendar.png` | The booking window: the festival calendar, with past days greyed out and a dot on today, the session times and the live total |
| `10-gift-box-arabic.png` | The gift box builder in Arabic, right to left: the same 50-box order, AED 8,808, with where the money goes |
| `11-phone-night.png` | The home page on a phone in dark mode: the night camp under the moon and stars |
| `12-retreat-enquiry.png` | A filled-in retreat enquiry: a school group of 30 for the Liwa heritage day in March 2027, with the live estimate (AED 8,100) and where it goes on WhatsApp |

---

## 8. How real people tested it

Informal usability tests, on the testers' own devices:

- **Festival visitor:** chose a workshop, date and group size, then tested the booking on WhatsApp. They found it straightforward and convenient.
- **Parent with children:** checked the profiles and prices for a family group. They found the pricing clear and liked seeing the families behind each craft.
- **Corporate customer:** built gift boxes at different quantities. The live pricing and payout breakdown showed them how an order supports the families and the co-op.

---

## 9. Team

- Afridha Fathima: Website development
- Asmaa Fatima Mirza: Project lead
- Bushra Afzal Hussain: Business model, brand and visual design
- Roqaiya Tabassum Abdul Rahman: Product and UX design
- Zohra Khazi: Research and testing
