> ## SITE DISABLED: PAYMENT PENDING TO ACELINK SOFTWARE SOLUTIONS PVT LTD
>
> The admin panel is intentionally switched off until the outstanding payment to
> Acelink Software Solutions Pvt Ltd is settled. Every page shows a
> "Payment Pending" notice.
>
> What was changed:
>
> - `index.html` is now a static notice page and no longer loads the React app.
> - `vercel.json` already rewrites every path to `index.html`, so all routes show the notice.
>
> To restore the admin panel, restore `index.html` from git history (or put the
> `<script type="module" src="/src/main.tsx">` tag back), then redeploy.

<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/7572fdeb-a227-4147-b5ef-f1c57c8c2282

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
