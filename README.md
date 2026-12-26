# CTI Analysis

Threat intelligence investigations by [Spellskite](https://github.com/Spellskite-coding), published as PDF reports.

Each report follows one case from the first lead to the conclusions: how the threat works, what infrastructure supports it, which leads held up and which did not.

## Browse the reports

All reports are in the [`reports`](reports) folder. File names start with the publication date, so the most recent one is at the bottom of the list:

```
YYYY-MM-DD_target_short-description.pdf
```

GitHub can display the PDFs in the browser. Download the file if you want clickable links or if a long report does not load.

## Reading the reports

**Confidence levels.** Conclusions are rated by the strength of the evidence behind them.

| Level | Meaning |
|---|---|
| High | Several independent sources agree, or the evidence is direct |
| Moderate | The evidence is credible but incomplete, and other explanations remain possible |
| Low | The evidence is thin; treat it as a lead to verify |

**Defanged indicators.** Domains and email addresses are written with brackets, as in `example[.]com`, to prevent accidental clicks. Remove the brackets before importing them into a tool.

**Indicators age.** Domains get resold and IP addresses are often shared. Check that an indicator is still relevant, and read the usage note next to it, before blocking anything.

## Method

- Open sources and passive analysis
- Facts, testimonies and hypotheses kept separate
- Limits and discarded leads documented alongside the findings
- Personal data of victims and private individuals left out

## Corrections

If you spot an error, or if a report concerns you and you want to respond, please [open an issue](../../issues) with the file name and a source. Do not post personal data in a public issue.

## Disclaimer

These reports are personal work, shared for information and defensive purposes. They reflect what was observable on the date of publication and do not represent the views of any employer. Being mentioned in a report is not an accusation of wrongdoing: read the confidence level and the context.
