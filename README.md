# GameNest Web Policies

Public legal & Google Play Data Safety web pages for **GameNest** (`com.karthik.gamenest`).

## Pages

- `index.html` — Landing hub linking all legal and account support pages
- `privacy-policy.html` — Privacy Policy (guest play, Firebase Auth/Firestore, Google Play Billing, AdMob, retention, deletion)
- `terms-and-conditions.html` — Terms & Conditions (Ad-Free Passes, rewarded ads, Virtual Coins, subscriptions, refunds)
- `account-deletion.html` — Account Deletion instructions (in-app 3-step + 48-hour recovery cooldown flow and email deletion request via `karthikch834@gmail.com`)

## Hosting via GitHub Pages

1. Open GitHub repository **Settings -> Pages**.
2. Under **Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
3. Use these published URLs in **Google Play Console**:
   - **Privacy policy URL:** `https://karthik-chellumahanthi.github.io/GameNest-web/privacy-policy.html`
   - **Data safety Delete account URL:** `https://karthik-chellumahanthi.github.io/GameNest-web/account-deletion.html`
