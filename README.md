# iphone-no-mac

A Claude skill that helps you put your own Expo app on a real iPhone, from Windows or Linux. You don't need a Mac or a paid Apple developer account.

[![Build test](https://github.com/Achref200/iphone-no-mac/actions/workflows/test.yml/badge.svg)](https://github.com/Achref200/iphone-no-mac/actions/workflows/test.yml)

[<img src="docs/preview.gif" width="400" alt="Video: the four steps to put your app on an iPhone without a Mac.">](https://github.com/Achref200/iphone-no-mac/blob/main/docs/video.mp4)

**[Watch the full video with sound (59 seconds)](https://github.com/Achref200/iphone-no-mac/blob/main/docs/video.mp4)**

## Install the skill

In Claude Code, send these two commands one after the other:

```
/plugin marketplace add Achref200/iphone-no-mac
```

```
/plugin install iphone-no-mac@iphone-no-mac
```

Or copy it by hand: [download this repository](https://github.com/Achref200/iphone-no-mac/archive/refs/heads/main.zip) and put the folder `skills/iphone-no-mac` inside `.claude/skills` in your user folder.

## Use it

Open Claude Code in your Expo project and write:

> Put this app on my iPhone.

Claude prepares the project, builds it on GitHub's Mac, downloads the app and guides you through the install. It asks before it pushes your code or starts a build.

You type your Apple ID yourself, in iloader. Claude never needs your password.

## What you need

- An app made with Expo (React Native), in a GitHub repository
- An iPhone and a USB cable
- A free Apple ID
- [iloader](https://github.com/nab138/iloader), a separate open-source tool that signs and installs the app. It is not made by Apple or by me.

## Without Claude

Follow [the guide](docs/GUIDE.md) and copy [ios.yml](skills/iphone-no-mac/assets/ios.yml) into your project.

<img src="docs/poster.png" width="420" alt="The four steps: make the app with Expo on your PC, GitHub's Mac builds it, iloader signs it with a free Apple ID, then you test it on your iPhone.">

## Good to know

- Xcode still builds the app, on GitHub's Mac. You don't install it.
- GitHub's standard machines are free for public repositories. Private ones use your plan's included amount.
- The free signature lasts 7 days. Then install again over the old app, and your data stays.
- A free Apple ID allows 3 of these apps per iPhone.
- It is for testing your own apps. The App Store needs Apple's paid account.

Made by [Achref Ben Yaagoub](https://github.com/Achref200). MIT license.
