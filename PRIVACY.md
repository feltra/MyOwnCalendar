# Privacy Policy — MyOwnCalendar

**Effective Date:** December 7, 2026  
**App Name:** MyOwnCalendar

This Privacy Policy explains how **MyOwnCalendar** accesses, uses, stores, and protects information obtained through Google APIs when you connect your Google account.

## 1. Information Accessed

MyOwnCalendar only accesses Google account data that you explicitly authorize via Google OAuth 2.0:

| Scope | Data Accessed | Why It Is Needed |
| --- | --- | --- |
| `https://www.googleapis.com/auth/calendar.calendarlist.readonly` | List of calendars in your account (calendar IDs, display names, colors, and access metadata). | Allows you to select which Google Calendars to display in your desktop calendar panel. |
| `https://www.googleapis.com/auth/calendar.events` | Calendar events (titles, start/end times, locations, descriptions, meeting links, recurrence metadata) on your selected calendars. | Displays upcoming meetings and notifications, and creates, edits, or deletes events solely when initiated by you. |

MyOwnCalendar does not request access to Gmail, Google Drive, Contacts, or any other Google services.

## 2. How Information Is Used

- To display your calendars and upcoming events locally in your desktop UI.
- To detect meeting links in your events so you can join meetings quickly.
- To create, update, or delete Google Calendar events strictly in response to your explicit user actions.
- To refresh OAuth access tokens automatically so your calendar stays synchronized.

## 3. Data Storage and Security

MyOwnCalendar operates entirely as a **local client application** on your device:

- **No developer backend:** There is no external server owned or operated by the developer. All requests are made directly over HTTPS from your computer to Google's official API endpoints (`accounts.google.com`, `oauth2.googleapis.com`, and `www.googleapis.com`).
- **Credential storage:** OAuth refresh tokens and client credentials are stored locally in your operating system's keyring (Secret Service / `libsecret`) when available, and local state files under `~/.local/state/omarchy/` are created with owner-only permissions (`0600`).
- **Event cache:** Synced calendar event summaries are cached locally on your machine under `~/.local/state/omarchy/` solely to render the desktop interface.

## 4. Data Sharing, Transfer, and Disclosure

- MyOwnCalendar **does not** sell, rent, trade, or transfer your Google user data to any third party.
- MyOwnCalendar **does not** use Google user data for advertising, marketing, analytics, user profiling, or training artificial intelligence / machine learning models.
- Because no data is transmitted to the developer, no human at MyOwnCalendar can view or access your calendar data.

## 5. Google API Services User Data Policy (Limited Use)

MyOwnCalendar's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 6. Data Retention and Deletion

Your calendar data and OAuth tokens are retained only on your local device for as long as you choose to keep MyOwnCalendar configured. You can remove all data and revoke access at any time:

1. **Delete local data:** Run `python3 fetch-events.py --purge-data` (or manually delete `~/.local/state/omarchy/google-auth.json`, `~/.local/state/omarchy/calendar-events.json`, and stored keyring entries for the calendar plugin).
2. **Revoke Google access:** Visit [Google Account Third-Party Access](https://myaccount.google.com/permissions), select **MyOwnCalendar**, and click **Remove Access**.

## 7. Changes to This Privacy Policy

This Privacy Policy may be updated from time to time to reflect changes in functionality or legal requirements. Any updates will be published with an updated effective date.

## 8. Contact

If you have questions about this Privacy Policy or how MyOwnCalendar handles your data, please contact `YOUR_CONTACT_EMAIL`.
