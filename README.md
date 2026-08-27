# RawToDNG Website & Developer Portal

Official landing page, privacy policy, and IAB Tech Lab compliant `app-ads.txt` publisher verification for the **RawToDNG** Android application.

## 🌐 Live URLs

- **Website Landing Page**: `https://valhalla94.github.io/rawtodng-site/`
- **Privacy Policy**: `https://valhalla94.github.io/rawtodng-site/privacy.html`
- **app-ads.txt**: `https://valhalla94.github.io/rawtodng-site/app-ads.txt`

---

## 📱 Google Play Console & AdMob Verification Setup

### 1. Set Developer Website in Google Play Console
1. Open [Google Play Console](https://play.google.com/console).
2. Navigate to your app **RawToDNG** > **Store presence** > **Store settings**.
3. In the **Website** field, enter your developer website URL (e.g., `https://valhalla94.github.io/rawtodng-site/` or your custom domain).
4. Save and publish the store listing update.

### 2. Verify `app-ads.txt` in Google AdMob
1. Go to [Google AdMob Console](https://apps.admob.com/) > **Apps** > **app-ads.txt**.
2. Locate **RawToDNG** and click **Check for updates** / **Run Scan**.
3. AdMob will crawl the site and verify the publisher record:
   ```
   google.com, pub-3819670092919184, DIRECT, f08c47fec0942fa0
   ```

---

## 📁 Repository Structure

```
├── .nojekyll       # Bypasses Jekyll build on GitHub Pages
├── index.html      # Modern Tailwind CSS landing page & showcase
├── privacy.html    # Google Play compliant Privacy Policy
├── app-ads.txt     # AdMob IAB Tech Lab verification record
└── README.md       # Documentation & deployment guide
```

---

## 🔧 Custom Domain Setup (Optional)
To attach a custom domain (e.g. `rawtodng.com`):
1. Create a `CNAME` file containing your domain: `echo "rawtodng.com" > CNAME`
2. Add DNS records at your domain registrar pointing to GitHub Pages:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` (for `www`): `valhalla94.github.io.`
