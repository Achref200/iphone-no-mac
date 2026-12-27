# Test your app on a real iPhone, without a Mac

For Expo (React Native) apps, from Windows or Linux. You need an iPhone, a USB cable, a GitHub account and a free Apple ID.
Xcode still does the build, but on GitHub's Mac. You never install it.

## 1. Make the app and push it

1. Create it: `npx create-expo-app@latest my-app`
2. In `app.json`, give it an ID of your own, inside `"ios"`: `"bundleIdentifier": "com.yourname.yourapp"`
3. Copy [`ios.yml`](../skills/iphone-no-mac/assets/ios.yml) into the project at `.github/workflows/ios.yml`
4. Push to GitHub, on the default branch. Commit `package-lock.json` too: the build needs it.

## 2. Let GitHub's Mac build it

1. On GitHub: Actions > iPhone app > Run workflow.
2. Wait. My app took 6 min 13 s.
3. Open the finished run, download `App` under Artifacts and unzip it. Inside is `App.ipa`.

If it says "The job was not acquired by Runner", GitHub had no free Mac. Press Re-run jobs.

Cost: standard GitHub machines are free for public repositories. A private repository uses your plan's included amount, and Mac minutes cost more than Linux ones. Check your billing page.

## 3. Sign and install it with iloader

1. On Windows, install iTunes first: iloader needs its iPhone driver.
2. Install iloader from https://iloader.app or https://github.com/nab138/iloader. Its authors say those are the only official downloads.
3. Plug in the iPhone, unlock it and tap Trust.
4. In iloader: sign in with your Apple ID, choose the iPhone, Import IPA, pick `App.ipa`.

iloader is not made by Apple, and you give it your Apple ID. It is open source. You can use a separate Apple ID for testing.

## 4. First launch on the iPhone

1. Settings > General > VPN & Device Management > your Apple ID > Trust.
2. Settings > Privacy & Security > Developer Mode > on. The iPhone restarts.
3. Open the app and test.

## Good to know

- Free signing lasts 7 days. Install again over the old app, without deleting it, and the data stays.
- A free Apple ID allows 3 of these apps per iPhone.
- Some Apple features, such as push notifications, need the paid developer account.
- This is for testing your own app. Publishing on the App Store needs the paid account.
- If one signing tool fails, try another. xtool failed for me with Apple error -20970; iloader worked the same day.
