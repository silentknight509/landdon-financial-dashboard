# "Stick It To The Man" Financial Dashboard - Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-file interactive financial dashboard combining tax calculation, retirement planning, and budget tracking with real-time cross-panel data flow.

**Architecture:** Single HTML file with embedded CSS and JavaScript. No external dependencies. All state managed in a central JavaScript object that auto-saves to localStorage. SVG-based visualizations for tax brackets, Canvas-based line chart for retirement projections. Tab-based UI with a persistent "Stick It To The Man" banner.

**Tech Stack:** Vanilla HTML5, CSS3, JavaScript (ES6+). No frameworks, no build tools, no external libraries.

**Design Doc:** `docs/plans/2026-02-24-financial-dashboard-design.md`

**Reference Data:** `tax calculations.xlsx` in project root (Landdon's original spreadsheet with 2024 bracket data)

---

### Task 1: HTML Scaffold and Core Layout

**Files:**
- Create: `index.html`

**Step 1: Create the HTML skeleton**

Build the foundational HTML structure with:
- Document head with meta viewport for mobile
- Top banner area (placeholder for "Stick It To The Man" stats)
- Profile selector dropdown in top-right
- Three tab buttons: Tax Calculator / Retirement Planner / Budget Tracker
- Three panel containers (only one visible at a time)
- Embedded `<style>` block with:
  - CSS custom properties for the color scheme (dark navy `#1a2332`, teal accent `#2ecc71`, highlight gold `#f39c12`, danger red `#e74c3c`)
  - CSS reset and box-sizing
  - Flexbox layout for top banner
  - Tab button styling (active state with bottom border accent)
  - Panel container styling (hidden by default, `.active` shows)
  - Card component styling (rounded corners, subtle shadow, white background)
  - Input/slider styling
  - Responsive breakpoints (stack on mobile)
- Embedded `<script>` block with:
  - Tab switching logic (click handler on tab buttons, toggle `.active` class on panels)
  - Placeholder `initApp()` function called on DOMContentLoaded

**Step 2: Verify in browser**

Open `index.html` in Chrome. Verify:
- Three tabs visible, clicking each shows its panel
- Banner area visible at top
- Color scheme applied
- Layout looks clean on both desktop width and narrow mobile width (use DevTools responsive mode)

**Step 3: Commit**

```bash
git add index.html
git commit -m "scaffold: HTML structure with tabs, layout, and color scheme"
```

---

### Task 2: Central State Management and Data Layer

**Files:**
- Modify: `index.html` (script section)

**Step 1: Build the state engine**

Add to the `<script>` section:

```javascript
// Central application state - single source of truth
const DEFAULT_STATE = {
  // Profile
  profileName: 'Default',

  // Tax inputs
  filingStatus: 'single', // 'single', 'married_jointly', 'married_separately', 'head_of_household'
  grossIncome: 100000,
  standardDeductionOverride: null, // null = use default for filing status
  taxYear: 2024,

  // Retirement inputs
  retirement401k: { contributionPct: 6, employerMatchPct: 3 },
  retirement403b: { contributionPct: 0, employerMatchPct: 0 },
  retirement457b: { contributionPct: 0, employerMatchPct: 0 },
  ira: { type: 'traditional', annualContribution: 0 },
  pension: { yearsOfService: 0, avgHighestSalary: 0, multiplierPct: 2, avgYears: 3 },
  projections: { currentAge: 30, retirementAge: 65, annualReturnPct: 7 },

  // Budget inputs
  stateTaxPct: 0, // WA has no state income tax, but configurable
  expenses: [
    { category: 'Housing', monthly: 0 },
    { category: 'Utilities', monthly: 0 },
    { category: 'Transportation', monthly: 0 },
    { category: 'Food', monthly: 0 },
    { category: 'Insurance', monthly: 0 },
    { category: 'Debt Payments', monthly: 0 },
    { category: 'Personal', monthly: 0 }
  ],

  // Scenarios
  savedScenarios: []
};
```

Add these functions:
- `loadState()` - reads from localStorage key `'sittm_profiles'`, returns parsed object or `{ profiles: [structuredClone(DEFAULT_STATE)], activeIndex: 0 }`
- `saveState()` - writes current profiles array to localStorage
- `getActiveProfile()` - returns `profiles[activeIndex]`
- `updateState(path, value)` - sets a nested property by dot-path (e.g., `'retirement401k.contributionPct'`), calls `saveState()`, then calls `recalcAll()`
- `recalcAll()` - placeholder that will trigger all panel recalculations (just `console.log('recalc')` for now)

Add tax bracket reference data:

```javascript
const TAX_BRACKETS = {
  2024: {
    single: [
      { min: 0, max: 11600, rate: 0.10 },
      { min: 11600, max: 47150, rate: 0.12 },
      { min: 47150, max: 100525, rate: 0.22 },
      { min: 100525, max: 191950, rate: 0.24 },
      { min: 191950, max: 243725, rate: 0.32 },
      { min: 243725, max: 609350, rate: 0.35 },
      { min: 609350, max: Infinity, rate: 0.37 }
    ],
    married_jointly: [
      { min: 0, max: 23200, rate: 0.10 },
      { min: 23200, max: 94300, rate: 0.12 },
      { min: 94300, max: 201050, rate: 0.22 },
      { min: 201050, max: 383900, rate: 0.24 },
      { min: 383900, max: 487450, rate: 0.32 },
      { min: 487450, max: 731200, rate: 0.35 },
      { min: 731200, max: Infinity, rate: 0.37 }
    ],
    married_separately: [
      { min: 0, max: 11600, rate: 0.10 },
      { min: 11600, max: 47150, rate: 0.12 },
      { min: 47150, max: 100525, rate: 0.22 },
      { min: 100525, max: 191950, rate: 0.24 },
      { min: 191950, max: 243725, rate: 0.32 },
      { min: 243725, max: 365600, rate: 0.35 },
      { min: 365600, max: Infinity, rate: 0.37 }
    ],
    head_of_household: [
      { min: 0, max: 16550, rate: 0.10 },
      { min: 16550, max: 63100, rate: 0.12 },
      { min: 63100, max: 100500, rate: 0.22 },
      { min: 100500, max: 191950, rate: 0.24 },
      { min: 191950, max: 243700, rate: 0.32 },
      { min: 243700, max: 609350, rate: 0.35 },
      { min: 609350, max: Infinity, rate: 0.37 }
    ]
  },
  2025: {
    single: [
      { min: 0, max: 11925, rate: 0.10 },
      { min: 11925, max: 48475, rate: 0.12 },
      { min: 48475, max: 103350, rate: 0.22 },
      { min: 103350, max: 197300, rate: 0.24 },
      { min: 197300, max: 250525, rate: 0.32 },
      { min: 250525, max: 626350, rate: 0.35 },
      { min: 626350, max: Infinity, rate: 0.37 }
    ],
    married_jointly: [
      { min: 0, max: 23850, rate: 0.10 },
      { min: 23850, max: 96950, rate: 0.12 },
      { min: 96950, max: 206700, rate: 0.22 },
      { min: 206700, max: 394600, rate: 0.24 },
      { min: 394600, max: 501050, rate: 0.32 },
      { min: 501050, max: 751600, rate: 0.35 },
      { min: 751600, max: Infinity, rate: 0.37 }
    ],
    married_separately: [
      { min: 0, max: 11925, rate: 0.10 },
      { min: 11925, max: 48475, rate: 0.12 },
      { min: 48475, max: 103350, rate: 0.22 },
      { min: 103350, max: 197300, rate: 0.24 },
      { min: 197300, max: 250525, rate: 0.32 },
      { min: 250525, max: 375800, rate: 0.35 },
      { min: 375800, max: Infinity, rate: 0.37 }
    ],
    head_of_household: [
      { min: 0, max: 17000, rate: 0.10 },
      { min: 17000, max: 64850, rate: 0.12 },
      { min: 64850, max: 103350, rate: 0.22 },
      { min: 103350, max: 197300, rate: 0.24 },
      { min: 197300, max: 250500, rate: 0.32 },
      { min: 250500, max: 626350, rate: 0.35 },
      { min: 626350, max: Infinity, rate: 0.37 }
    ]
  }
};

const STANDARD_DEDUCTIONS = {
  2024: { single: 14600, married_jointly: 29200, married_separately: 14600, head_of_household: 21900 },
  2025: { single: 15000, married_jointly: 30000, married_separately: 15000, head_of_household: 22500 }
};

const IRS_LIMITS = {
  2024: { _401k: 23000, _403b: 23000, _457b: 23000, ira: 7000, catchup401k: 7500, catchupIra: 1000 },
  2025: { _401k: 23500, _403b: 23500, _457b: 23500, ira: 7000, catchup401k: 7500, catchupIra: 1000 }
};

const FICA_RATE = 0.0765;
const SS_WAGE_BASE = { 2024: 168600, 2025: 176100 };
```

Add core tax calculation function:

```javascript
function calculateTax(taxableIncome, brackets) {
  let totalTax = 0;
  const breakdown = [];
  for (const bracket of brackets) {
    const incomeInBracket = Math.max(0, Math.min(taxableIncome, bracket.max) - bracket.min);
    const taxInBracket = incomeInBracket * bracket.rate;
    breakdown.push({ ...bracket, income: incomeInBracket, tax: taxInBracket });
    totalTax += taxInBracket;
  }
  return { totalTax, breakdown };
}
```

**Step 2: Verify in browser**

Open browser console. Run:
- `getActiveProfile()` should return default state object
- `updateState('grossIncome', 150000)` should log 'recalc' and persist
- Refresh page, `getActiveProfile().grossIncome` should still be 150000
- `calculateTax(100000, TAX_BRACKETS[2024].single)` should return totalTax close to 17400

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: central state management, tax brackets, and calculation engine"
```

---

### Task 3: Tax Calculator Panel - Inputs and Calculation

**Files:**
- Modify: `index.html` (tax panel HTML + script section)

**Step 1: Build the Tax Calculator panel HTML**

Inside the tax panel container, add:
- Filing status: 4 radio buttons styled as pill toggles (Single / Married Filing Jointly / Married Filing Separately / Head of Household)
- Gross annual income: text input with dollar formatting (on blur, format with commas; on focus, show raw number)
- Standard deduction: text input pre-filled from `STANDARD_DEDUCTIONS` based on filing status, editable
- Tax year: dropdown (2024 / 2025)
- Tax bracket table showing: bracket number, range, rate, income in bracket, tax in bracket
- Two rows of the table: "Before Retirement" and "After Retirement" (second row will be wired up in Task 5)
- Summary card below the table:
  - Gross Income
  - Standard Deduction
  - Pre-tax Retirement Contributions (placeholder $0 until Task 5)
  - Taxable Income
  - Total Federal Tax
  - Effective Tax Rate

**Step 2: Wire up tax calculation**

Add `renderTaxPanel()` function that:
1. Reads `grossIncome`, `filingStatus`, `taxYear`, `standardDeductionOverride` from active profile
2. Looks up correct brackets and standard deduction
3. Calculates taxable income = gross - standard deduction (floored at 0)
4. Calls `calculateTax()` with taxable income
5. Populates the bracket table rows
6. Populates the summary card
7. Formats all dollar values with `$` and comma separators, percentages with 1 decimal

Add input event listeners:
- Filing status radio change -> `updateState('filingStatus', value)` + update standard deduction display
- Gross income blur -> parse number, `updateState('grossIncome', value)`
- Standard deduction blur -> `updateState('standardDeductionOverride', value)`
- Tax year change -> `updateState('taxYear', value)` + update standard deduction

Call `renderTaxPanel()` from `recalcAll()`.

**Step 3: Verify in browser**

- Enter $100,000 gross income as single filer
- Tax owed should be approximately $17,400 (matching Landdon's spreadsheet: $16,536 with his bracket thresholds, difference due to 2024 vs his year)
- Switch to married filing jointly at $300,000 - tax owed should be approximately $52,000-57,000
- Change filing status - standard deduction should update automatically
- Values should persist on page refresh

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: tax calculator panel with bracket table and real-time calculation"
```

---

### Task 4: Tax Bracket Visualization (SVG)

**Files:**
- Modify: `index.html` (add SVG chart above the bracket table)

**Step 1: Build the bracket visualization**

Add a `renderBracketChart()` function that generates an inline SVG element:
- Container width: 100% of panel (responsive)
- Two horizontal stacked bars, each ~40px tall with 16px gap:
  - Top bar: "Before Retirement Contributions"
  - Bottom bar: "After Retirement Contributions" (initially identical, will diverge in Task 5)
- Each segment colored by bracket rate:
  - 10%: `#27ae60` (green)
  - 12%: `#2ecc71` (light green)
  - 22%: `#f1c40f` (yellow)
  - 24%: `#e67e22` (orange)
  - 32%: `#e74c3c` (red)
  - 35%: `#c0392b` (dark red)
  - 37%: `#8e44ad` (purple)
- Segment width proportional to income in that bracket
- Brackets with $0 income get 0 width (not shown)
- Label inside each segment if wide enough: rate + dollar amount (e.g., "22% - $47,950")
- Small labels below the bar showing bracket boundaries

Call `renderBracketChart()` from `renderTaxPanel()`.

**Step 2: Verify in browser**

- At $100,000 single: should see 3 colored segments (10%, 12%, 22%)
- At $300,000 married: should see 4 segments
- Changing income should resize segments smoothly
- Labels should be readable

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: SVG tax bracket visualization with before/after bars"
```

---

### Task 5: Retirement Planner Panel

**Files:**
- Modify: `index.html` (retirement panel HTML + script section)

**Step 1: Build the Retirement Planner panel HTML**

Inside the retirement panel container, add account cards:

**401(k) Card:**
- Contribution %: range slider (0-100, step 1) + text input showing %
- Dollar amount: read-only, auto-calculated (`grossIncome * pct / 100`)
- Employer match %: range slider (0-20, step 0.5) + text input
- Employer match $: read-only, auto-calculated
- IRS limit indicator: if contribution > annual limit, show warning in orange text
- Total going to retirement: your contribution + employer match

**403(b) Card:** Same layout, same fields

**457(b) Card:** Same layout, same fields

**IRA Card:**
- Type toggle: Traditional / Roth (pill buttons)
- Annual contribution: text input
- IRS limit indicator

**Pension Estimator Card:**
- Years of service: number input
- Average highest salary: dollar input
- Salary average period: dropdown (3-year / 5-year)
- Multiplier: number input (default 2%)
- Estimated annual pension: read-only = years * salary * multiplier / 100
- Estimated monthly pension: read-only = annual / 12

**Summary Card at bottom:**
- Total annual retirement contributions (all accounts)
- Total employer contributions
- Total taxable income reduction (pre-tax contributions only; Roth IRA excluded)
- Estimated annual pension income

**Step 2: Wire up calculations and cross-panel integration**

Add `renderRetirementPanel()` function that:
1. Reads all retirement inputs from active profile
2. Calculates dollar amounts from percentages
3. Checks IRS limits and shows warnings
4. Calculates total pre-tax contribution = 401k + 403b + 457b + traditional IRA
5. Stores computed `totalPreTaxContribution` on the profile for other panels to read
6. Populates all read-only fields

**Critical cross-panel wiring:**
Update `renderTaxPanel()` to:
1. Read `totalPreTaxContribution` from retirement calculations
2. Calculate adjusted taxable income = gross - standard deduction - totalPreTaxContribution
3. Run `calculateTax()` twice: once without retirement deduction, once with
4. Show both results in the bracket table (before/after rows)
5. Calculate and display "Taxes Avoided" = tax before - tax after
6. Update the "After Retirement" bar in the SVG bracket chart

Add slider + text input sync:
- Slider `input` event updates text input and calls `updateState()`
- Text input `change` event updates slider and calls `updateState()`

Call `renderRetirementPanel()` from `recalcAll()` (before `renderTaxPanel()` since tax needs retirement data).

**Step 3: Verify in browser**

- Set $100,000 single, 401k at 6% with 3% employer match
- 401k contribution should show $6,000, employer match $3,000
- Tax panel should now show two rows: before ($17,400ish) and after (lower)
- "Taxes avoided" should show the difference
- SVG chart should show the "after" bar with smaller/fewer segments
- Set 401k to 48% (Landdon's example): contribution $48,000, should match spreadsheet's $10,555 taxes avoided approximately
- Set married filing jointly at $300,000 with 6% 401k, 2% match: should approximate Landdon's sheet ($4,320 taxes avoided)

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: retirement planner panel with 401k/403b/457b/IRA/pension and tax integration"
```

---

### Task 6: Retirement Projection Chart (Canvas)

**Files:**
- Modify: `index.html` (add canvas chart to retirement panel)

**Step 1: Build the projection chart**

Add a `<canvas>` element to the retirement panel below the account cards.

Add `renderProjectionChart()` function that:
1. Reads current age, retirement age, annual return % from profile
2. Calculates year-by-year balance for each account:
   - Starting balance: $0 (or allow user to enter current balance - add field to each account card)
   - Each year: `balance = (balance + annualContribution + employerMatch) * (1 + returnRate/100)`
3. Draws on canvas:
   - X-axis: age (current to retirement)
   - Y-axis: dollar amount (auto-scaled)
   - Separate colored lines for 401k, 403b, 457b, IRA
   - Thick line for combined total
   - Grid lines for readability
   - Axis labels with dollar formatting
   - Legend in top-left
4. Tooltip on hover: show year, age, and balance for each account at that point
5. Pension shown as a horizontal dashed line representing annual pension income (or as equivalent "if you had to save this yourself" lump sum)

Add to account cards: "Current Balance" input field (default $0) for each account type.

Add to retirement panel: age/retirement-age/return-rate inputs row above the chart.

Call `renderProjectionChart()` from `renderRetirementPanel()`.

**Step 2: Verify in browser**

- Set current age 30, retirement 65, 7% return, 401k at 10% on $100k income
- Should see an upward-curving line over 35 years
- Final balance should be roughly $1M+ (compound growth of $10k/year at 7% for 35 years)
- Hover over the line should show tooltip with values
- Change contribution % - chart should update

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: retirement projection chart with compound growth visualization"
```

---

### Task 7: Budget Tracker Panel

**Files:**
- Modify: `index.html` (budget panel HTML + script section)

**Step 1: Build the Budget Tracker panel HTML**

Inside the budget panel container, add:

**Income Breakdown Card (all read-only, auto-populated):**
- Gross Annual Income: from tax panel
- Federal Tax: from tax panel (after retirement deductions)
- State Tax: calculated from `stateTaxPct` input (editable %)
- FICA (Social Security + Medicare): `min(grossIncome, SS_WAGE_BASE) * 0.0620 + grossIncome * 0.0145`
- Total Retirement Contributions: from retirement panel (employee portion only)
- **Net Annual Take-Home:** gross - federal - state - FICA - retirement
- **Net Monthly Take-Home:** annual / 12

**Expense Entry Card:**
- List of expense categories, each with:
  - Category name (editable text)
  - Monthly amount (editable dollar input)
  - Annual amount (read-only, monthly * 12)
- "Add Category" button at bottom
- "Remove" button (X icon) on each row (except prevent removing all)
- Total Monthly Expenses row at bottom

**Budget Summary Card:**
- Monthly Take-Home: $X
- Monthly Expenses: $Y
- **Monthly Surplus/Deficit: $Z** (green text if positive, red if negative, bold)
- Annual Surplus/Deficit
- "What If" projection: "If you invested your $Z/month surplus at [input]% for [input] years, you'd have $[calculated]"
  - Uses same compound growth formula: FV = PMT * ((1+r)^n - 1) / r where r = monthly rate, n = months

**Step 2: Wire up calculations**

Add `renderBudgetPanel()` function that:
1. Reads gross income, federal tax (from tax calc), state tax %, retirement contributions
2. Calculates FICA correctly (SS capped at wage base, Medicare uncapped)
3. Calculates net take-home
4. Reads expense array, sums them
5. Calculates surplus/deficit
6. Calculates "what if" projection
7. Populates all fields

Add expense input event listeners:
- Category name change -> update state
- Monthly amount change -> update state, recalc annual and totals
- Add category -> push new entry to expenses array, re-render
- Remove category -> splice from expenses array, re-render

Call `renderBudgetPanel()` from `recalcAll()`.

**Step 3: Verify in browser**

- At $100k single, 6% 401k, no state tax:
  - Federal tax ~$16,100 (after $6k deduction)
  - FICA ~$7,650
  - Retirement ~$6,000
  - Net take-home ~$70,250/year = ~$5,854/month
- Add $2,000/month in expenses -> surplus should be ~$3,854/month
- Change 401k to 15% -> take-home drops, but switching to tax tab shows more taxes avoided
- "What if" at 7% for 20 years with $3,854/month surplus should show ~$1.9M

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: budget tracker panel with income breakdown, expenses, and what-if projections"
```

---

### Task 8: "Stick It To The Man" Banner

**Files:**
- Modify: `index.html` (top banner HTML + script)

**Step 1: Build the persistent banner**

Update the top banner area to show real-time stats:

Layout: horizontal row of 4 stat cards (stack on mobile), dark background matching app theme:

1. **Taxes Avoided** (annual)
   - Dollar amount, large bold text
   - Subtitle: "by making smart retirement contributions"

2. **Money to Retirement** (annual)
   - Dollar amount: total of your contributions + all employer matches
   - Subtitle: "building your future, not the government's"

3. **Effective Tax Rate**
   - Percentage, large text
   - Subtitle: "vs [marginal rate]% marginal rate"

4. **Retirement at [age]**
   - Projected total balance at retirement age
   - Subtitle: "plus $X/year pension" (if pension configured)

Add `renderBanner()` function that reads computed values from the tax and retirement calculations and populates these four cards.

Call `renderBanner()` at the end of `recalcAll()`.

**Step 2: Verify in browser**

- All four stats should update when ANY input changes on any panel
- $100k single, 6% 401k + 3% match:
  - Taxes avoided should be ~$1,300
  - Money to retirement should be $9,000 ($6k + $3k match)
  - Effective rate should be ~16%
- Increase 401k to 20% - taxes avoided jumps, money to retirement jumps, effective rate drops

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 'Stick It To The Man' banner with real-time financial stats"
```

---

### Task 9: Profile System

**Files:**
- Modify: `index.html` (profile UI + script)

**Step 1: Build profile management**

Update the profile dropdown in the top bar:
- Dropdown showing all profile names
- "New Profile" button (+ icon) -> prompts for name, creates profile from DEFAULT_STATE
- "Rename" button (pencil icon) -> inline edit of current profile name
- "Delete" button (trash icon) -> confirm dialog, prevents deleting last profile

Update `loadState()` / `saveState()` to handle the profiles array correctly.

Add "Save to File" button:
- Creates a JSON blob of the current profile
- Triggers browser download as `{profileName}-financial-plan.json`
- File includes a version number for future compatibility

Add "Load from File" button:
- Opens file picker for `.json` files
- Validates the file structure
- Creates a new profile with the loaded data (or offers to overwrite current)

**Step 2: Verify in browser**

- Create a new profile "Edra", switch to it, set married filing jointly at $85,000
- Switch back to "Default" - should still have its own values
- Save "Default" to file, delete it, load it back from file - values should be restored
- Refresh page - all profiles should persist

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: multi-profile system with save/load file support"
```

---

### Task 10: Scenario Comparison

**Files:**
- Modify: `index.html` (scenario comparison UI + script)

**Step 1: Build scenario comparison**

Add a "Save Scenario" button to the top bar (bookmark icon):
- Saves a snapshot of all current computed values (not inputs) with a user-provided label
- Stored in `savedScenarios` array on the profile

Add a "Compare Scenarios" button that opens a modal/overlay:
- Shows a table with scenarios as columns
- Rows: gross income, filing status, total retirement %, taxes before, taxes after, taxes avoided, effective rate, monthly take-home, monthly surplus, projected retirement balance
- Highlight cells where scenarios differ significantly (>10% difference)
- "Delete Scenario" button on each column
- "Close" button to dismiss

**Step 2: Verify in browser**

- Set up a scenario (6% 401k), save as "Conservative"
- Change to 15% 401k, save as "Aggressive"
- Open compare - should see two columns with clear differences highlighted
- Taxes avoided should be notably higher in Aggressive
- Take-home should be lower in Aggressive

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: scenario comparison with side-by-side snapshot analysis"
```

---

### Task 11: Print View and Polish

**Files:**
- Modify: `index.html` (print styles + final polish)

**Step 1: Add print stylesheet**

Add `@media print` CSS block:
- Hide tab buttons, profile controls, scenario buttons, sliders
- Show ALL three panels stacked vertically (not tabbed)
- Show the banner stats
- Clean black-on-white styling
- SVG chart prints correctly
- Canvas chart: add a pre-print handler that copies canvas to an `<img>` tag (canvas doesn't print well in all browsers)
- Page breaks between panels
- Add "Generated on [date]" footer

Add "Print Summary" button in the top bar that calls `window.print()`.

**Step 2: Add final UI polish**

- Number formatting helper: all dollar values use `$XX,XXX.XX`, percentages use `XX.X%`
- Input validation: prevent negative numbers, non-numeric input
- Smooth transitions when switching tabs (CSS opacity/transform transition, 200ms)
- Hover effects on cards (subtle shadow increase)
- Focus styles on inputs (teal outline matching accent color)
- Empty state messages on panels before data is entered
- Tooltips on complex fields (e.g., "Standard deduction is the amount you can subtract from gross income before calculating taxes")

**Step 3: Test print**

- Fill in realistic data across all panels
- Click Print Summary
- Verify print preview shows all three panels, banner, and chart
- No controls or interactive elements visible in print

**Step 4: Mobile responsive check**

- Open in Chrome DevTools responsive mode
- At 768px: tabs should still work, cards stack vertically
- At 375px (iPhone): everything readable, no horizontal scroll, inputs usable
- Banner stats should stack on small screens

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: print view, input validation, responsive polish, and tooltips"
```

---

### Task 12: Final Verification and Accuracy Check

**Files:**
- No new files. Verification only.

**Step 1: Cross-reference with Landdon's spreadsheet**

Test these exact scenarios from `tax calculations.xlsx`:

**Scenario A (Single File sheet):**
- Filing status: Single
- Gross income: $100,000
- 401k contribution: 48%
- Employer match: 6%
- Expected: ~$10,555 taxes avoided, ~$54,000 to retirement

**Scenario B (Married Filing Jointly sheet):**
- Filing status: Married Filing Jointly
- Gross income: $300,000
- 401k contribution: 6%, employer match: 2%
- 403b: 0%, 457b: 0%
- Expected: ~$4,320 taxes avoided, ~$24,000 to retirement

Verify bracket-by-bracket calculations match the spreadsheet (with allowance for different year bracket thresholds).

**Step 2: Edge case testing**

- $0 income: should show $0 everywhere, no errors
- $10,000 income (below standard deduction): $0 taxable, $0 tax
- $1,000,000 income: should hit top bracket correctly
- 401k at 100%: should trigger IRS limit warning
- All retirement accounts maxed: total reduction should be capped correctly
- No expenses entered: surplus should equal take-home

**Step 3: Final commit**

If any bugs found, fix and commit:

```bash
git add index.html
git commit -m "fix: accuracy corrections from spreadsheet cross-reference"
```

---

## Execution Notes

**Total estimated tasks:** 12
**All code goes in:** `index.html` (single file)
**No external dependencies.** Everything is vanilla HTML/CSS/JS.
**Test by opening in browser** after each task. No test framework needed.
**Reference Landdon's spreadsheet** (`tax calculations.xlsx`) for calculation verification.
