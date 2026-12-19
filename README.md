# Lab Cost-per-Test Calculator

**What does one lab result really cost?** A free, open-source tool that compares up to three laboratory analysers on the number that actually matters: the true cost of each reported result.

🔗 **Live demo:** [dinargpt.github.io/lab-cost-calculator](https://dinargpt.github.io/lab-cost-calculator/)

![Screenshot of the calculator comparing three analysers](assets/screenshot.png)

## Why I built it

I sell and market in vitro diagnostic analysers in Algeria. In almost every tender, labs compare one number: the **reagent price per test** on the quote. But a lab also pays for:

- **Controls** run every day
- **Calibrations** every week or month
- **Repeats and reruns**
- **Reagent lost** to dead volume and expiry
- **Consumables** (cuvettes, tips)
- The **analyser itself** and its **service contract**

The cheapest reagent on paper is often not the cheapest result. This calculator makes those hidden costs visible, so a lab manager and a sales rep can discuss the real economics in five minutes.

## What it does

- Compares **three analysers side by side**, including reagent-rental placements (analyser price = 0)
- Shows the **true cost per reportable result** and the **hidden cost** above the quoted reagent price
- Breaks each cost down in a **stacked bar**: reagents, waste & repeats, controls, calibration, consumables, equipment
- Calculates **margin per test**, **annual margin** and **payback time** of the analyser
- Writes a **plain-language conclusion**: which option wins and how much it saves per year
- **Share a scenario** with one link: all inputs are stored in the URL
- **English / French**, currencies **DZD, EUR, USD**, print to PDF
- 100% client-side: no data leaves the browser

## How the maths works

```
reportable results / year = patient tests per day × working days
tests actually run        = results × (1 + repeat rate) + control tests per day × working days
reagent spend             = tests run × reagent cost ÷ (1 − reagent lost %)
calibration               = calibrations per month × 12 × cost per calibration
consumables               = tests run × consumables per test
equipment                 = analyser price ÷ depreciation years + service contract
true cost per result      = total yearly cost ÷ reportable results
hidden cost               = true cost per result − quoted reagent price
```

## Tech

One self-contained `index.html`: HTML, CSS and vanilla JavaScript, no framework, no build step, no dependencies. Open the file in a browser and it works.

## Use it

- Online: open the live demo
- Offline: download `index.html` and open it
- Host your own copy: fork the repo and enable GitHub Pages

The example values are illustrative. Enter the figures from your own quotes.

## About

Built by **Adil Amroune**, group marketing director in medical diagnostics (Algeria / France), with [Claude](https://claude.ai).
[LinkedIn](https://www.linkedin.com/in/adil-amroune-15874a183) · [More projects](https://github.com/dinargpt)

## License

MIT
