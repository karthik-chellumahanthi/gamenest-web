# GameNest Web Policies

Public legal & Google Play Data Safety web pages for **GameNest**.

## Pages

- `index.html` — Landing hub linking all legal and account support pages
- `privacy-policy.html` — Privacy Policy (guest play, Firebase Auth/Firestore, Google Play Billing, AdMob, retention, deletion)
- `terms-and-conditions.html` — Terms & Conditions (Ad-Free Passes, rewarded ads, Virtual Coins, subscriptions, refunds)
- `account-deletion.html` — Account Deletion instructions (immediate in-app 3-step flow and email deletion request via `karthikch834@gmail.com`)

## Hosting via Vercel

1. Sign in to [Vercel](https://vercel.com) and click **Add New... -> Project**.
2. Import the `karthik-chellumahanthi/GameNest-web` repository.
3. Keep **Framework Preset** as **Other**, **Build Command** empty, and **Output Directory** as `.` (or default), then click **Deploy**.
4. Use your deployed Vercel URLs in **Google Play Console**:
   - **Privacy policy URL:** `https://<your-vercel-domain>/privacy-policy.html`
   - **Data safety Delete account URL:** `https://<your-vercel-domain>/account-deletion.html`

