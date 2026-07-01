# QH Nurse Pay Calculator

A fortnightly pay calculator for Queensland Health nurses (Nurse-RN NRG6-1).

## Features

- Fortnightly shift grid with automatic weekend penalty loading
- Shift types: Day (8h), Afternoon (8h +12.5%), Night (10h +15%), Public Holiday (+150%), Leave, Sick
- Overtime: first 2 hrs ×1.5, remaining ×2.0 (weekends all ×2.0)
- Saturday +50% and Sunday +100% applied automatically
- Pre-tax deductions: salary packaging and voluntary super sacrifice
- Income tax estimate using 2024–25 Stage 3 rates (no tax-free threshold)
- Employer super (11.5%) shown separately
- Works offline — no internet needed after first load
- Installable as a home screen app on iPhone and Android

## Pre-loaded settings (from payslip)

| Setting | Value |
|---|---|
| Base hourly rate | $61.5539 |
| Laundry allowance | $4.77 /fortnight |
| Salary packaging | $354.46 /fortnight |
| Voluntary super | $356.92 /fortnight |
| Tax scale | No tax-free threshold |

All settings are adjustable via the Settings button.

## How to host on GitHub Pages

1. Create a new GitHub repository (e.g. `nurse-pay-calc`)
2. Upload `index.html` and `README.md` to the repository
3. Go to **Settings → Pages**
4. Under **Source**, select **Deploy from a branch**
5. Choose **main** branch and **/ (root)** folder, then click **Save**
6. After a minute your app will be live at:
   `https://YOUR-USERNAME.github.io/nurse-pay-calc`

## How to install as an app

**iPhone / iPad**
1. Open the GitHub Pages URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**

**Android**
1. Open the URL in **Chrome**
2. Tap the **three-dot menu ⋮**
3. Tap **Add to Home screen**

## Disclaimer

Tax estimates are calculated using 2024–25 ATO bracket rates and may differ slightly from actual payslip withholding due to ATO coefficient table rounding. Always verify against your official payslip.
