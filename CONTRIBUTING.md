# Contributing

Three ways to add an app, in order of how little work they are for you.

## 1. The form

[Submit an app through this form.](https://forms.gle/HNXqmDs13FqeHFMJ8) It takes a minute and you do not need a GitHub account. Submissions get reviewed in batches.

## 2. An issue

[Open an app submission issue.](../../issues/new?template=app-submission.yml) Same questions as the form, if you would rather stay on GitHub.

## 3. A pull request

Edit `README.md` and add a row to the right category table. Keep the columns in order: app, what it does, notes.

```markdown
| [App Name](https://apps.apple.com/us/app/slug/id123456789) | What it does, in one or two sentences. | AUv3 |
```

## What gets in

An app belongs here if it makes, records, processes or plays music and sound on iPhone or iPad. Instruments, samplers, sequencers, hosts, effects, recorders, editors, tuners and metronomes all count. So do the toys.

What does not get in:

- Apps that are gone from the App Store. An app that still works but stopped getting updates is fine, with a note saying so.
- Streaming and listening apps, unless you make something with them.
- Apps for other platforms, even if a mobile version exists somewhere.
- Anything you cannot link to a real App Store page. The one exception so far is Chiptune, which has no listing, so it links to the developer's site.

## How to write a description

One or two sentences saying what the app is and what it does. Name the maker when it tells the reader something, as in Moog or Klevgrand.

Write what the app is, not whether you like it. "A tape loop looper whose speed changes while it records" is useful. "The best looper on iOS" is not, and it will get edited.

Facts the directory does not carry:

- No prices. They change, go on sale, and differ by country. `Free` and `Pay once` are the only money tags, and only when the developer says so.
- No ratings or star counts.
- No version numbers, unless a specific version is the only one that does the thing you are describing.

## The notes column

Use these tags, comma separated, and only when you have checked:

| Tag | Meaning |
| --- | --- |
| `AUv3` | Loads as an Audio Unit v3 plugin in a host |
| `iPad` | iPad only |
| `Duo` | Built for the iPhone Duo's folding screen |
| `Free` | Free to download, core app included |
| `Pay once` | One purchase, no subscription |

Leave the cell empty if none apply. An empty cell means nobody has checked, not that the answer is no.

## Categories

The sixteen categories are in the README. An app goes in the one that describes what you mostly use it for, and in one category only. Drambo is a modular groovebox and a host, and it sits under hosts because that is how most people run it.

To propose a new category, open an issue and name three apps that would go in it and have nowhere good to sit now. The categories are also the options in the submission form, so adding one means changing both.

## Fixing things

Dead links, wrong names, apps pulled from the store, and descriptions that have gone stale are all worth an issue or a pull request. Say which row and what is wrong.
