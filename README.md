# psoar.org

Website for the **Psychedelic Society of Arkansas** (PSoAR). Built with [Astro](https://astro.build) and published
on GitHub Pages. Merging a pull request into `main` publishes the site; see [docs/DEPLOY.md](docs/DEPLOY.md).

## Where things live

| To change…                                  | Edit                                                     |
| ------------------------------------------- | -------------------------------------------------------- |
| **Events**                                  | **Google Calendar.** Not this repository (see below).    |
| **Newsletter posts on the home page**       | **Substack.** Not this repository.                       |
| Latest newsletter issue (monthly)           | `src/data/latest-substack.html` (paste Substack's embed code); photo: `src/assets/newsletter/latest.jpg` |
| Resource links, books, videos               | `src/data/resources.ts`                                  |
| Reading list and the 3 featured articles    | `src/data/articles.ts`                                   |
| Mission / vision / purpose                  | `src/data/about.ts`                                      |
| Partner organizations (NSMH, PATH)          | `src/data/partners.ts`                                   |
| Chapters (location, email, Facebook link)   | `src/data/chapters.ts` (seals in `src/assets/chapters/`) |
| Logos and photos                            | `src/assets/`                                            |
| Email, store, donate, chapter form, Facebook, EIN | `src/config/site.ts`                                     |
| Contact form connection                     | `src/config/site.ts` → `contactForm` (see below)          |
| Calendar or Substack address                | `src/config/feeds.json`                                  |
| Header menu                                 | `src/data/nav.ts`                                        |
| Colors and fonts                            | `src/styles/global.css`                                  |
| Page layouts                                | `src/pages/*.astro`                                      |
| Old WordPress addresses that forward        | `src/data/old-urls.json`                                 |

Each data file starts with a comment explaining how to add an entry. Copy an existing entry and change it.

## Events (Google Calendar)

The Events page and the home page read the **PSoAR Google Calendar** directly. Add, change, or cancel events in
Google Calendar as usual; the site picks them up at its daily update (about 5 am Arkansas time). To update right
away: **Actions → Deploy site to GitHub Pages → Run workflow**.

Tips for good-looking events:

- **Location:** a street address (it becomes a map link) or a meeting link (it shows as "Online").
- **Description:** the first sentence or two appear on the home page. Put the RSVP/ticket link in the description
  (or the event's own link); the first link becomes the **More info / RSVP** button.
- Repeating events, moved or cancelled single dates, and all-day or multi-day events all work.
- Every event up to 12 months ahead is shown (`monthsAhead` in `src/config/feeds.json`), including all the
  upcoming dates of repeating events, however long ago the series started.

Visitors can subscribe to the whole calendar (Google or Apple/Outlook) or add single events to their own calendar
from the site.

## Newsletter (Substack)

The home page shows the **latest issue** as a card: a photo, the issue's title and summary, and a "Read on
Substack" link. Once a month, when a new issue is out:

1. On Substack, open the post → **Share** (or the ⋯ menu) → **Embed**, and copy the code.
2. In `src/data/latest-substack.html`, replace the old embed code with the new one. Keep the note at the top.
   The site reads the title, summary and link from that code.
3. Optional: to change the photo, replace `src/assets/newsletter/latest.jpg` (a wide landscape photo works
   best; it's cropped to 16:9). The photo stays the same from issue to issue until you change it. Delete the
   file to show the card without a photo.
4. Commit and merge. The site republishes with the new issue.

The build also tries to download the latest posts from Substack automatically and would show those instead, but
Substack currently refuses those downloads from GitHub's servers (a harmless warning in the Actions log).

## Contact form

The form sends to a Google Form, whose responses go to a linked Google Sheet. To connect it:

1. Create a Google Form with four questions: **Name** (short answer), **Email** (short answer), **Subject** (short
   answer), **Message** (paragraph). In **Responses**, click **Link to Sheets** to create the spreadsheet. Turn on
   email notifications for new responses if you'd like (Responses → ⋮ → Get email notifications).
2. In the form editor: ⋮ menu → **Get pre-filled link**, type anything into each field, click **Get link**, and
   copy it. It looks like
   `https://docs.google.com/forms/d/e/<FORM_ID>/viewform?usp=pp_url&entry.111=a&entry.222=b&entry.333=c&entry.444=d`.
3. In `src/config/site.ts`, set `contactForm.action` to `https://docs.google.com/forms/d/e/<FORM_ID>/formResponse`
   and fill in each field's `entry.NNN` key. If the form collects email through **Settings → Responses → Collect
   email addresses: Responder input** instead of a question, use `emailAddress` as the email key. ("Verified" won't
   work: it needs a Google sign-in.)

Until it's connected, the form is disabled and shows the email address instead.

## Working on the site

You need Node 24 (`nvm use` picks it up from `.nvmrc`).

```bash
npm install
npm run dev          # live preview at http://localhost:4321 (downloads events + newsletter first)
npm test             # tests for the calendar and newsletter readers
npm run check        # type/code check
npm run build        # writes the finished site to dist/
python3 tools/check-site.py   # broken-link check on dist/
```

If you're offline, `npm run dev` keeps the last downloaded events (or shows the "no upcoming events" message).

## TODO before launch

- [ ] **Connect the contact form** (above).
- [ ] **Refresh the reading list.** The articles carried over from the old site date from 2008–2018. Add newer
      ones at the top of `src/data/articles.ts` and mark the best three `featured: true`.
- [ ] **Chapter Facebook links.** Central Arkansas and Eureka Springs link to a Facebook search for now; put each
      group's own address in `src/data/chapters.ts`. Fayetteville shows "coming soon" until it has one.
- [ ] **Video titles** on the Resources page (`title` in `src/data/resources.ts`, for screen readers).
- [x] **Launch:** Pages, custom domain, DNS and `noindex: false` are done ([docs/DEPLOY.md](docs/DEPLOY.md)).
