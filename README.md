# MyOwnCalendar

Homepage, Privacy Policy, Terms of Service, and Google OAuth App Verification checklist for **MyOwnCalendar** — a local desktop Google Calendar integration.

## Repository Contents

- `docs/index.html` — Public app homepage (describes MyOwnCalendar, scopes, and links to Privacy Policy & Terms of Service).
- `docs/privacy.html` / `PRIVACY.md` — Privacy Policy including the required **Google API Services User Data Policy (Limited Use)** disclosure.
- `docs/terms.html` / `TERMS.md` — Terms of Service.
- `docs/styles.css` — Styling for the static GitHub Pages site.
- `.github/workflows/pages.yml` — GitHub Actions workflow to publish `docs/` to GitHub Pages.

## 1. Replace Placeholders Before Publishing

Search and replace these two placeholders across the repo (`docs/`, `PRIVACY.md`, `TERMS.md`, `LICENSE`):

| Placeholder | Replace with |
| --- | --- |
| `YOUR_GITHUB_USERNAME` | Your GitHub username (lowercase) |
| `YOUR_CONTACT_EMAIL` | Your developer support/privacy contact email |

Also add your Google Search Console verification token when you reach Step 3:

- `YOUR_GOOGLE_SITE_VERIFICATION_TOKEN` in `docs/index.html` (uncomment the `<meta name="google-site-verification" ... />` tag)

## 2. Publish to GitHub Pages

1. Create a public GitHub repository named `MyOwnCalendar` under your account.
2. Push this repository:
   ```bash
   git remote add origin git@github.com:YOUR_GITHUB_USERNAME/MyOwnCalendar.git
   git push -u origin main
   ```
3. In GitHub → **Settings → Pages**:
   - Under **Build and deployment → Source**, choose **GitHub Actions** (uses `.github/workflows/pages.yml`), **or** choose **Deploy from a branch** (`main` / `/docs`).
4. Verify your live HTTPS URLs load without login:
   - Homepage: `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/`
   - Privacy Policy: `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/privacy.html`
   - Terms of Service: `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/terms.html`

## 3. Verify Site Ownership in Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console) using the **same Google account** that owns your Google Cloud project.
2. Add a **URL prefix** property for `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/` (or your custom domain).
3. Choose the **HTML tag** verification method, paste the token into `docs/index.html`, uncomment the `<meta name="google-site-verification" ... />` tag, commit, and push.
4. Click **Verify** in Google Search Console once GitHub Pages finishes deploying.

> **Important note on `github.io` vs. a custom domain:**
> Google Cloud's **Authorized domains** check sometimes rejects `github.io` during full OAuth verification because you do not control the root `github.io` domain. If Google Cloud rejects `YOUR_GITHUB_USERNAME.github.io` in **Branding → Authorized domains**, point an inexpensive custom domain at GitHub Pages (add a `docs/CNAME` file + DNS records) and verify that custom domain in Google Search Console instead.

## 4. Configure Google Auth Platform (Google Cloud Console)

In **Google Cloud Console → Google Auth Platform**:

1. **Branding**:
   - **App name:** `MyOwnCalendar`
   - **User support email:** your email
   - **App home page:** `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/`
   - **Application privacy policy link:** `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/privacy.html`
   - **Application terms of service link:** `https://YOUR_GITHUB_USERNAME.github.io/MyOwnCalendar/terms.html`
   - **Authorized domains:** your verified domain
   - **Developer contact information:** your email
2. **Data Access (Scopes)**:
   - `https://www.googleapis.com/auth/calendar.calendarlist.readonly`
   - `https://www.googleapis.com/auth/calendar.events`
3. **Audience**:
   - Click **Publish app** (moves status from *Testing* to *In production*).
   - Note: For personal use on accounts that permit unverified apps, publishing alone removes the "currently being tested" block and 7-day token expiry. Proceed to Step 5 only if you need Google's full verification badge (for example, to remove the unverified warning or satisfy Workspace policies).

## 5. Submit for Google OAuth App Verification

In **Google Cloud Console → Google Auth Platform → Verification Center**, Google requires:

### Scope Justifications (ready to paste)

- **`https://www.googleapis.com/auth/calendar.calendarlist.readonly`**:
  > MyOwnCalendar is a local Linux desktop calendar utility. It reads the user's calendar list (names, IDs, and colors) solely so the user can select which Google Calendars to display in their desktop calendar panel and status bar. No data is transmitted to or stored on any developer server.
- **`https://www.googleapis.com/auth/calendar.events`**:
  > MyOwnCalendar displays the user's upcoming events and meeting links in a local desktop panel and lets the user create, edit, and delete events on their selected calendars directly from the desktop UI. All API calls happen directly from the user's computer to Google's APIs; no third-party server receives or stores calendar data.

*(Tip: If you only need to view meetings and never create/edit events from the desktop widget, switching to `calendar.events.readonly` reduces scope sensitivity and makes review smoother.)*

### Demo Video Checklist (Unlisted YouTube Video)

Google requires a short English screen recording (unlisted YouTube link) demonstrating:
1. Launching the sign-in flow (`python3 ~/google-auth.py`).
2. The Google OAuth consent screen in the browser with the **address bar clearly visible showing your `client_id`** and the exact requested scopes.
3. Completing consent and returning to the localhost callback success page.
4. Showing the app displaying the list of calendars (`calendar.calendarlist.readonly`).
5. Showing events fetched from Google Calendar, plus creating/editing/deleting a test event (`calendar.events`).
