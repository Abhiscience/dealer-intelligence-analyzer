# Dealer Intelligence Analyzer

A single-page tool that turns dealer performance reports into an action plan. Upload screenshots, PDFs, Excel or CSV files, choose an analysis lens, and it returns KPI gaps, revenue impact and recommendations.

## How to use it

1. Download `index.html` and open it in a browser.
2. Enter your own Anthropic API key.
3. Choose a lens, add your reports and run the analysis.

## Before you use real data

- Your files are sent to the Anthropic API for analysis. Remove customer names, phone numbers and registration numbers first.
- The key is used directly from the browser, so treat this as a personal prototype. Don't host it with a key built in.
- AI can misread a report. Check figures against the source before acting on them.

## Related work

[Dealer aftersales copilot](https://github.com/Abhiscience/dealer-service-app) covers similar questions with explicit business rules instead of an AI model.

Author: [Abhinav Sharma](https://github.com/Abhiscience)
