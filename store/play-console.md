# Play Console checklist: Doable

Everything Google Play asks for, with the answers ready to copy. Only the account owner can fill in these forms, sign and publish.

## 1. Before the first upload

1. **Make the upload key** (once, keep it safe). See `CUSTOMIZE.md` section 3:
   `keytool -genkeypair -v -keystore release.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`
2. **Add the 4 repository secrets**: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
3. **Merge to `main`** (or run the *Android build* workflow by hand). The new release on GitHub then has a signed `doable.aab`. Every build gets a higher version code (the run number), so each upload is accepted.
4. **Turn on GitHub Pages** (Settings → Pages → branch `main`, folder `/`) so the privacy policy is online at
   `https://maheshsurada9434.github.io/doable/privacy.html`. Open it once in a browser to check before you paste it into Play Console.
5. In Play Console, keep **Play App Signing** on (the default). Google holds the app signing key, and your `release.jks` is only the upload key.

## 2. Store listing (Grow → Store presence → Main store listing)

| Field | What to use |
| --- | --- |
| App name | `Doable: To-Do & Daily Planner` (from `store/listing.md`) |
| Short description | from `store/listing.md` (75 of 80 characters) |
| Full description | from `store/listing.md` (under 2,000 of 4,000 characters) |
| App icon | `store/play-icon-512.png` (512 × 512, PNG) |
| Feature graphic | `store/feature-graphic.png` (1024 × 500) |
| Phone screenshots | `store/screenshot-1.png` … `screenshot-6.png` (1080 × 1920), in this order |
| Category | Application → Productivity |
| Tags | To-do list, Planner, Productivity (pick what Play offers) |
| Contact email | Required. Use an address you are happy to show publicly. |
| Website | `https://maheshsurada9434.github.io/doable/` (optional) |

Screenshot order: live sky (Today) → Hinglish typing → month calendar → task details → focus timer → streak and activity map. The screenshots use demo tasks from `store/make/seed.html`.

Tablet and Chromebook screenshots are optional. They only matter if you want Play to feature the app on large screens.

## 3. App content (Policy → App content)

### Privacy policy
`https://maheshsurada9434.github.io/doable/privacy.html`

### Ads
**No**, the app does not contain ads.

### App access
**All functionality is available without special access.** There is no sign-in.

### Content rating (IARC questionnaire)
- Category: **All other app types** (utility, productivity, communication…).
- Violence, fear, sexuality, nudity, bad language, drugs, alcohol, tobacco, crude humour: **No** to all.
- Gambling or simulated gambling: **No**.
- Do users interact or exchange content with each other in the app? **No.** *Share my day* only hands a picture and text to another app the user picks, and Doable has no chat, profiles or user content from others.
- Does the app share the user's current location? **No.**
- Can users buy digital goods? **No.**
- Is it a web browser or search engine? **No.**

Expected result: **Everyone / PEGI 3 / IARC 3+**.

### Target audience and content
- Target age groups: **13 and over** (13–15, 16–17, 18+). Leaving out under-13 keeps the app outside the Families programme, which has extra rules.
- Could the app unintentionally appeal to children? **No.**

### Data safety
- Does your app collect or share any of the required user data types? **No.**
  Doable keeps tasks, lists, notes and settings only on the device, has no account, no analytics, no crash reporting and no ads, and makes no network requests of its own. Data that never leaves the device does not count as "collected" for this form.
- Because nothing is collected, Play skips the questions about encryption in transit and data deletion requests.
- If Play asks for a **data deletion** link anyway, use the privacy policy URL. Its "Deleting your data" section explains that uninstalling removes everything.

### Advertising ID
**No**, the app does not use an advertising ID.

### Government apps, financial features, health, news
**No** to each. Doable is none of these.

### Exact alarm or other permission declarations
Doable uses Capacitor's Local Notifications plugin for reminders at exact times. If App content shows a question about **exact alarms**, the honest answer is that reminders the user sets on a task are the app's core feature and must arrive at the time the user picked. If a later build is rejected over this permission, it can be removed and reminders will arrive a few minutes late instead.

## 4. Releasing

1. **Testing → Closed testing**: create a track, upload `doable.aab`, add testers by email list or Google Group.
2. New **personal** developer accounts need **at least 12 testers opted in for 14 days in a row** before Production unlocks ([Google's page](https://support.google.com/googleplay/android-developer/answer/14151465)). Organisation accounts skip this.
3. **Production**: apply for access after the test, then create a release with the same or a newer `doable.aab`, write the release notes, and send for review. Reviews usually take a few days.

Release notes for 1.3.0:

```
New look: a live sky on Today with a countdown to your next task.
Type tasks in Hinglish, like "Gym kal subah 7 baje".
Month calendar, 18-week activity map and streaks.
Focus timer with 15, 25, 45 or 60 minutes.
Quick actions to add, jump and change settings from one box.
```

## 5. Remaking the screenshots

Open `store/make/seed.html` from the site in a phone-sized window (it loads demo tasks and opens the app), capture each view at 9:16, then frame them with a blue background and caption like the files in `store/`. Opening `seed.html` replaces the tasks in that browser, so use a browser profile without your real tasks.
