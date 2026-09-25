# Emerging — Newsletter Landing Page

Single-page sign-up for the newsletters of the Emerging podcast hosts, Ben Nichols (The 22) and Patricio Misitrano (Misitrano Consulting).

Static HTML, no build step: open `index.html` or deploy the folder to any static host.

## Form → GoHighLevel

On submit the page POSTs JSON to a GHL Inbound Webhook (`WEBHOOK_URL` in `index.html`):

```json
{
  "first_name": "Jane",
  "last_name": "Doe",
  "full_name": "Jane Doe",
  "email": "jane@example.com",
  "newsletter_ben": "yes",
  "newsletter_patricio": "yes",
  "newsletters": "The 22 (Ben Nichols), Misitrano Consulting (Patricio Misitrano)",
  "source": "Emerging landing page",
  "page_url": "https://...",
  "submitted_at": "2026-09-25T08:15:00.000Z"
}
```

In the GHL workflow, branch on `newsletter_ben` / `newsletter_patricio` = `yes` to subscribe the contact to each list.

## Local preview

```bash
python -m http.server 5188
```

## Fonts

Brand fonts are Mongoose Bold (headlines) and Aptos Mono (body). The page uses Anton and DM Mono from Google Fonts as stand-ins.
