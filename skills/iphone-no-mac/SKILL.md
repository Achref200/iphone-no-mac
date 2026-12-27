---
name: iphone-no-mac
description: Put an Expo (React Native) app on a real iPhone from Windows or Linux, without owning a Mac, installing Xcode or paying for an Apple developer account. Sets the bundle ID, adds a GitHub Actions workflow that builds an unsigned .ipa on GitHub's Mac, downloads it, then guides the user through signing and installing it with iloader and a free Apple ID. Use when the user wants to test or install their app on an iPhone without a Mac, build an .ipa from Windows, sideload their own app, or renew an app whose 7-day signature expired.
---

# Test an app on an iPhone without a Mac

Four steps: prepare the app, build on GitHub's Mac, sign and install with iloader, first launch.
Speak to the user in plain words and in their language. One step at a time: say what you did, then what they must do.

Be accurate: Xcode does run, on GitHub's Mac. Say "no Mac of your own", never "no Xcode involved".

## What stays with the user

- Ask before creating a repository, committing, pushing, starting a build or making a repository public. Say what will happen and any cost.
- Apple ID, password and verification code: the user types them in iloader. Never ask for them, type them or store them.
- Only for apps the user made or has the right to install.

## 0. Look first

Check, without changing anything:
- `package.json` has `expo`. If not, stop: the workflow is for Expo only. For Flutter or bare React Native, say it needs a different build step and offer to adapt it.
- `package-lock.json` exists. With yarn, pnpm or bun, change the install step and the `cache` value in the workflow to match.
- `git remote -v`, the default branch, `gh auth status`, and whether the repository is public or private.
- Which Expo SDK and which Node version the project needs.
- An `ios/` folder that is committed: `expo prebuild` may overwrite hand-made changes in it. Ask before going on.

Only renewing an expired app? The old `.ipa` still works if they kept it: go to step 3.

## 1. Prepare the app

1. In `app.json` or `app.config.*`, set `expo.ios.bundleIdentifier` if missing, for example `com.theirname.theirapp`. It must be unique. Do not change an existing one: iOS would treat it as another app, with empty data.
2. Copy `assets/ios.yml` from this skill to `.github/workflows/ios.yml`. If a file is already there, compare and ask.
3. Run the project's own type check or tests, if any. A failed cloud build costs minutes.
4. With the user's yes, commit and push. The file must be on the default branch, or GitHub shows no "Run workflow" button.

## 2. Build on GitHub's Mac

Cost: standard machines are free for public repositories. Private ones use the plan's included amount, and Mac minutes cost more than Linux ones. Tell the user before starting on a private repository. Never make a repository public just to save money without asking, and check it for secrets first.

```
gh workflow run ios.yml
gh run list --workflow ios.yml --limit 1
gh run watch <id> --exit-status
gh run download <id> --name App --dir iphone-build
```

Run the watch in the background. One real app took about 6 minutes. Keep `iphone-build/` out of git. Without `gh`: Actions > iPhone app > Run workflow, then download `App` under Artifacts and unzip it.

Check the result before going on: `App.ipa` must contain `Payload/<name>.app/main.jsbundle`.

If it fails, read `gh run view <id> --log-failed`:

| Sign | Cause |
| --- | --- |
| prebuild asks for a bundle identifier | step 1.1 is missing |
| `npm ci` complains about the lock file | run `npm install`, commit the lock file |
| "The job was not acquired by Runner" | GitHub had no free Mac. Nothing is wrong with the app: `gh run rerun <id>` |
| `macos-26` is unknown | use a current label from GitHub's list of hosted runners |
| no `main.jsbundle` | the build is not Release |
| compile error in a package | align versions with `npx expo install --check` |

## 3. Sign and install with iloader

The user does this part. Check https://github.com/nab138/iloader for current steps first: these tools change often.

1. Windows: install iTunes, for its iPhone driver. Mac: nothing. Linux: usbmuxd.
2. Install iloader only from https://iloader.app or its GitHub releases. Its authors name no other official source.
3. Plug in the iPhone, unlock it, tap Trust.
4. In iloader: sign in, choose the iPhone, Import IPA, pick `App.ipa`. Give the full path of the file.

Say once: iloader is open source but not made by Apple, and it receives their Apple ID. A separate Apple ID for testing is an option.

If Apple refuses the sign-in, do not blame the password at once. In December 2026 xtool failed with error -20970 while iloader worked. Search the tool's open issues for the error code.

## 4. First launch

1. Settings > General > VPN & Device Management > their Apple ID > Trust.
2. Settings > Privacy & Security > Developer Mode > on. The iPhone restarts.
3. Open the app. Only call it done when the user says it opens.

## Tell the user at the end

- The free signature lasts 7 days. Give the exact date. Install again over the old app, without deleting it, and the data stays.
- A free Apple ID allows 3 of these apps per iPhone.
- Push notifications and some other Apple features need the paid account. So does the App Store.
- After a code change: push, build again, install over the old app.
