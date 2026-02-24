# Financial Dashboard Design - "Stick It To The Man"

## Overview

A single-file web application (HTML/CSS/JS) that combines three financial planning functions into one interactive dashboard: tax calculation, retirement/investment planning, and budget tracking. All three panels share data in real time, creating a feedback loop that shows the true impact of financial decisions.

**Audience:** Landdon, his wife Edra (teacher), his daughter, family and friends.
**Technical requirements:** Zero setup. Double-click an HTML file or visit a hosted URL. Works in any modern browser.

## Architecture

- Single self-contained HTML file with embedded CSS and JavaScript
- No external dependencies, no build tools, no frameworks
- Three interconnected panels accessed via tabs
- Persistent "Stick It To The Man" dashboard banner at the top
- Data stored in browser localStorage with JSON file export/import for backup
- Multiple user profiles supported

### Data Flow

```
Gross Income (entered once)
    |
    v
[Tax Calculator] <---> [Retirement Planner]
    |                        |
    | (taxable income        | (contribution amounts
    |  after deductions)     |  reduce taxable income)
    |                        |
    v                        v
[Budget Tracker] <--- net take-home after taxes & contributions
```

All panels react instantly when any input changes.

## Panel 1: Tax Calculator

### Inputs
- Filing status: Single / Married Filing Jointly / Married Filing Separately / Head of Household
- Gross annual income
- Standard deduction (pre-filled with current year default, editable)
- Tax year selector (2024/2025 brackets pre-loaded)

### Visualization
- Horizontal stacked bar chart showing income distributed across brackets
- Each segment: bracket rate, dollar amount in bracket, tax owed
- Second "adjusted" bar below showing brackets AFTER retirement deductions
- Empty brackets grayed out

### Summary
- Gross income
- Total deductions (standard + retirement)
- Taxable income
- Tax owed before retirement deductions
- Tax owed after retirement deductions
- **Taxes avoided** (highlighted)
- Effective tax rate

## Panel 2: Retirement & Investment Planner

### Account Cards
Each account type has its own input card:

**401(k):**
- Contribution % (slider + text input)
- Dollar amount (auto-calculated)
- Employer match %
- Employer match dollar amount
- Annual IRS contribution cap warning

**403(b):** Same structure (for teachers/non-profits)

**457(b):** Same structure (for government/teacher employees)

**IRA:** Traditional/Roth toggle, contribution amount

### Teacher Pension Estimator
- Years of service
- Average highest salary (3-year or 5-year configurable)
- Pension multiplier % (typically 1-2% per year)
- Estimated monthly and annual pension at retirement

### Projection Chart
- Line chart: projected balances over time
- Inputs: current age, retirement age, expected annual return %
- Separate lines for each account + combined total
- Pension shown as equivalent annual income
- Hover for year-by-year breakdown

### Stick It To The Man Totals
- Total taxable income reduction
- Tax dollars avoided this year
- Cumulative retirement wealth projection

## Panel 3: Budget Tracker

### Income (auto-populated)
- Gross annual income (from tax panel)
- Minus: federal tax (after retirement deductions)
- Minus: state tax estimate (flat % input)
- Minus: FICA/SS/Medicare (7.65% auto-calculated)
- Minus: total retirement contributions
- **= Net monthly take-home pay**

### Expense Categories
Editable list with defaults:
- Housing (rent/mortgage, property tax, insurance)
- Utilities (electric, gas, water, internet, phone)
- Transportation (car, insurance, gas, maintenance)
- Food (groceries, dining out)
- Insurance (health, life, dental)
- Debt payments (student loans, credit cards)
- Personal (clothing, entertainment, subscriptions)
- Custom user-defined categories

### Summary
- Monthly take-home
- Monthly expenses
- **Monthly surplus/deficit** (green/red)
- Annual surplus
- "What if" projection: surplus invested at X% over Y years

### Cross-Panel Feedback Loop
Adjusting retirement contributions on Panel 2:
- Reduces taxable income on Panel 1
- Reduces take-home on Panel 3
- But increases taxes avoided and retirement projections
- User sees the real tradeoff in real time

## UI/UX

### Layout
- Top bar: app name, "Stick It To The Man" running totals, profile selector
- Three tabs: Tax / Retirement / Budget
- Clean, modern design with dark blue/green color scheme
- Mobile-responsive

### Profile System
- Multiple profiles via dropdown (Landdon, Edra, daughter, etc.)
- Each profile stores all inputs independently
- "Save to File" exports current profile as JSON
- "Load from File" imports a profile
- Auto-saves to localStorage

### Scenario Comparison
- "Save Scenario" snapshots current configuration
- "Compare" mode shows two scenarios side by side

### Print/Share
- "Print Summary" generates a clean printable view
- Useful for teaching sessions with family

## Data Persistence

1. **Primary:** localStorage auto-save (transparent to user)
2. **Backup:** JSON file download/upload for portability and backup
3. No server, no accounts, no cloud dependencies
