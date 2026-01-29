# IT3040 – ITPM Assignment 1 (Option 1)

## System Under Test
https://www.swifttranslator.com/

## Testing Type
- Functional Testing (Positive & Negative)
- UI Automation using Playwright

## Setup Instructions
1. Install Node.js (LTS)
2. Install dependencies:
   npm install
3. Install Playwright browsers:
   npx playwright install

## Run Automation Tests
Run tests using Chromium:
npx playwright test --project=chromium --headed

## View Test Report
npx playwright show-report
