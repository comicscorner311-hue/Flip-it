# Sketchbook flip-through: going live with ads

This folder is the whole website: `index.html` is the app, `ads.txt` is for Google ads.

## How the ads work

- **Recording is free.** No ad.
- **Downloading:** the user taps "Watch a short ad to download", a rewarded ad plays, and the video downloads when the ad finishes.
  - If they close the ad early, the download stays locked and they can try again.
  - If Google has no ad to show, the video downloads anyway, so nobody gets stuck.
- **Side panel:** a normal display ad sits at the bottom of the side panel.
- **Until you add your ad codes,** a grey placeholder ad (5-second countdown) and an "Ad space" box show instead, so you can test everything now.

## Step 1: Put the site online

Pick one of these:

- **Easiest:** go to app.netlify.com/drop and drag this folder onto the page. You get a free link right away.
- **On your own domain:** in your domain settings, point a subdomain such as `flip.ahmedhossam.org` to Netlify (Netlify shows you the exact record to add).
- **GitHub Pages** also works: upload the files to a repository and turn on Pages.

Google ads need a real domain. A free `*.netlify.app` link is fine for testing, but apply for ads with your own domain.

## Step 2: Apply for AdSense (the panel ad)

1. Sign up at adsense.google.com with your site's address.
2. Before applying, add two simple pages: an **About** page and a **Privacy policy** page. A tool page alone can be rejected for having too little content.
3. In AdSense, open **Privacy & messaging** and turn on the consent message. Google requires it for visitors from Europe and the UK.
4. Once approved, create a **Display ad** unit. Note two values:
   - your publisher id, which looks like `ca-pub-1234567890123456`
   - the ad slot id, which looks like `1234567890`
5. Open `ads.txt`, replace `pub-XXXXXXXXXXXXXXXX` with your own id (without `ca-`), and upload it next to `index.html`.

## Step 3: Get a rewarded ad unit (the download ad)

Rewarded ads for websites run through **Google Ad Manager**, a separate account from AdSense.

1. Apply for Google Ad Manager at admanager.google.com.
2. Once approved, go to Inventory → Ad units → New ad unit, and choose the **Rewarded** format.
3. Note the ad unit path, which looks like `/1234567/sketchbook_rewarded`.

Until this account is approved, the app will still work: downloads stay free, with no ad.

## Step 4: Paste your codes into the app

1. Open `index.html` in any text editor.
2. Search for `ADS SETTINGS`.
3. Fill in the three values:

```js
const ADS={
  rewardedUnit:'/1234567/sketchbook_rewarded',
  adsenseClient:'ca-pub-1234567890123456',
  panelSlot:'1234567890'
};
```

4. Save the file and upload it again.

You can fill in only the AdSense values first and add `rewardedUnit` later.

## Step 5: Test

- Record a short video and tap the download button. A real ad should play, then the video downloads.
- New ad accounts often show blank ads for the first day or two. That's normal.
- Never click your own ads. Google can close the account for it.
