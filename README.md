<p align="center"><img src="docs/images/icon.png" width="104" height="104" alt="Finances app icon"></p>

<h1 align="center">Finances</h1>

<p align="center"><strong>What you can spend, in&nbsp;one&nbsp;number.</strong><br>A budget app for iPhone, iPad and Mac.</p>

<p align="center">Closed source. This page is for ideas, bugs, translations and the changelog.</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6808028545"><img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us" height="44" alt="Download on the App Store"></a>&nbsp;&nbsp;&nbsp;<a href="https://apps.apple.com/app/id6808028545?platform=mac"><img src="https://tools.applemediaservices.com/api/badges/download-on-the-mac-app-store/black/en-us" height="44" alt="Download on the Mac App Store"></a>
</p>

<p align="center"><a href="https://app.ecomvision.team/finances/web/">Web version</a> (in Russian) &nbsp;&nbsp;&nbsp; <a href="README.ru.md">На русском</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/hero-dark.webp">
  <img src="docs/images/en/hero-light.webp" width="100%" alt="A card from the app under a green wave of light. Free until December 22: $374.40. Two payments are counted, and a line shows their days.">
</picture>

Finances adds up your accounts, takes away the bills that are due and the reserve you want to keep, and shows what is left to spend. The calendar button sets how far to look: until payday, a week ahead or to the end of the month. The card above looks a week ahead, and “How it’s calculated” gives every line:

| Until December 22 | Amount |
|:--|--:|
| In your accounts | $566.07 |
| Two bills | −$41.67 |
| Reserve | −$150.00 |
| **Free to spend** | **$374.40** |

The app works without an account. There are no ads in it and nothing that tracks you.

## Logging an expense

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/entry-dark.gif">
  <img src="docs/images/en/entry-light.gif" width="100%" alt="The line “Coffee 2x4.50 #work” turns into a $9 café expense. Then the phrase “Two coffees for 9 and a taxi for 12” turns into two entries.">
</picture>

Type “Coffee 2x4.50 #work” and the app fills in the amount, the category and the account. Or say “Two coffees for 9 and a taxi for 12” and check the two entries it made. Speech is recognized on your device.

## Forecast

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/forecast-dark.webp">
  <img src="docs/images/en/forecast-light.webp" width="100%" alt="A chart of the balance from January to May. The balance by May 31 is $9,916.05, the lowest point is −$775.60 on January 9, and the note says: on January 9 you’ll be $925.60 short of the reserve.">
</picture>

Your balance 3, 6 or 12 months ahead, built from bills, income and usual spending. If money is going to run short, you see the date and the amount while there is still time to move a payment. You can also try on a purchase and watch the line change.

## Plan

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/plan-dark.webp">
  <img src="docs/images/en/plan-light.webp" width="100%" alt="Four category limits with bars: groceries $382.50 of $840, transport $47.31 of $240, leisure $141 of $360, subscriptions $0 of $105. A tick on each bar marks today.">
</picture>

Limits, bills, income and the reserve on one page. The tick on each bar marks an even pace for today: groceries are right on it, transport is well under. Bills and income repeat on any schedule, and a bill can record itself on the day it is due.

## Assistant

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/ask-dark.webp">
  <img src="docs/images/en/ask-light.webp" width="100%" alt="The question “Where did my money go this month?” and the spending by category: groceries $382.50, leisure $141, cafés $74.10, transport $47.31, home $37.20.">
</picture>

Ask in your own words and get an answer from your own records. The assistant follows built-in rules and runs on your device. It may add a general tip, but it won’t tell you what to buy or invest in.

## Privacy

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/en/private-dark.webp">
  <img src="docs/images/en/private-light.webp" width="100%" alt="The same card twice: with amounts, and with every amount turned into dots.">
</picture>

One tap on the eye hides every amount.

- Your records are stored on your device.
- Sync is optional. Records are encrypted on the device first, and the server cannot read them.
- The app never asks for a bank login, a password or a one-time code.

The [privacy policy](https://app.ecomvision.team/finances/privacy/en/) says what is stored and where.

## Also in the app

- Goals with a savings plan, and a wish list that shows from which day a purchase won’t get in the way of your bills
- Loans, mortgages and installments: each payment reduces the debt, and prepayment is worked out in advance
- Net worth on one screen: cards, cash, deposits, investments and debts, in any currency
- Split receipts, money lent and borrowed, refunds linked to the purchase
- Siri, Shortcuts, Control Center and widgets
- Import from PDF, Excel and CSV statements and from screenshots, with a duplicate check before anything is saved
- Export to Excel, CSV and JSON
- Sync between iPhone, iPad, Mac and the web, and a family budget

Keeping your records is free, with no time limit. The assistant, detailed analytics, loan and deposit calculators, statement import, sync and the family budget are paid. The [website](https://app.ecomvision.team/finances/en/#pricing) lists what is included.

## Devices and languages

| Where | What you need |
|:--|:--|
| iPhone, iPad | iOS 18, iPadOS 18 or later |
| Mac | macOS 26 or later |
| Browser | any modern one |

The app speaks English, German, Russian and Spanish. The web version is in Russian for now.

## Ideas, bugs and translations

[Suggest an idea](../../issues/new?template=idea.yml), [report a bug](../../issues/new?template=bug.yml) or [fix a translation](../../issues/new?template=translation.yml). English and Russian are both fine.

Issues are public, so please leave out bank statements, real amounts and account numbers. For anything personal, write to hello@ecomvision.team.

## About this repository

The code of the app is not here. This is its public side: the [changelog](CHANGELOG.md), the [roadmap](docs/ROADMAP.md), [answers to common questions](docs/FAQ.md), the [glossary](docs/GLOSSARY.md) for translators and the issue tracker. To get an email about each new version, choose Watch, Custom, Releases.

Made by [EcomVision](https://ecomvision.team). The texts and pictures are under the [license](LICENSE).

<sub>Apple, the Apple logo, iPhone, iPad, Mac and Siri are trademarks of Apple Inc., registered in the U.S. and other countries. App Store and Mac App Store are service marks of Apple Inc. Finances is not a bank.</sub>
