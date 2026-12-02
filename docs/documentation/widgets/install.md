# Home Credit Online Calculator

This guide applies to the current calculator version **v0.16**. For a list of changes, see [Calculator Versions](./release-notes).

> This calculator variant can only be used by bound partners. For unbound partners ("referrers"), a standalone calculator variant is available - more info [here](/docs/documentation/dev-env#3-external-repayment-calculator-issued-by-home-credit)

The calculator (whose code runs in the customer's browser) needs to obtain data about possible installments. It calls the corresponding Home Credit API endpoints via HTTP GET. These requests must contain an HTTP header with the appropriate API key.

## Deployment Options

You can deploy the calculator to your e-shop in two ways. In both cases the page uses the same `<hc-calc>` element, the same parameters and the same result-processing function – the only difference is **where the `app.js` file is loaded from** (step 4).

| | **A) Hosted by HC (recommended)** | **B) File on the e-shop's server** |
|---|---|---|
| Where `app.js` is | on the Home Credit server (`https://kalkulacka.cdn.homecredit.cz/app.js`) | on your web server |
| Calculator updates | automatic, within a few minutes of release | manual – you have to upload each new version yourself |
| Fonts | the calculator loads them itself | you add them to the page header |
| Suitable for | most e-shops | e-shops that must not load scripts from a third-party domain (e.g. due to internal security rules) |

- **Not sure? Choose option A.** Deployment is simpler and you don't have to take care of updates – HC releases new calculator versions (fixes, text changes, new features) and the e-shop starts using them without any change on its side.
- **Choose option B** only if you need full control over the code running on your pages.

Steps 1–3 are **exactly the same** for both options, step 4 differs.

## Modifying the E-shop Website

On the page with products for which the customer can choose to buy on installments, you need to:

### 1. Add a button (or similar element) "Buy on Installments"

The button launches the calculator for the given product. The HTML element will have the `onclick` event handling set up – launching the helper function `showCalc()`.

```html
<button onclick="showCalc()">Nákup na splátky</button>
```

### 2. Implement the helper function `showCalc()`

The function contains the data needed to display the calculator.

- `productSetCode` – constant provided by HC
  - for testing purposes:
    - CZ: ***COCHCONL***
    - SK: ***COCHCONL***

> This parameter specifies the Home Credit product set to be used for the calculation. If the product is included in a special promotion (e.g., "0% interest") for which the calculation falls under a promotional product set, this set needs to be used in this step. **It is desirable that the e-shop's product management can easily set this property (alternatively, this option can be set e.g. for a selected product category). Selecting a specific product then leads to using the promotional product set (`productSetCode`) when initializing the calculator.**

- `price` – price of the given product (basket) in minor units (hellers / cents)
- `language` – language in which the calculator runs: `cs-CZ` or `sk-SK`. If not provided, Czech is used.
- `downPayment` – down payment amount in minor units (hellers / cents), can be 0
- `fixDownPayment` – disables optional down payment support
- `dataCalculatorBaseUrl` – fixed URL provided by HC
  - for testing purposes:
    - CZ: `https://apicz-test.homecredit.cz/verdun-train/public/v1/calculator/`
    - SK: `https://apisk-test.homecredit.sk/verdun-train/public/v1/calculator/`
  - in production environment:
    - CZ: `https://api.homecredit.cz/public/v1/calculator/`
- `apiKey` – API key, constant provided by HC
  - for testing purposes:
    - CZ: ***calculator_test_key*** / ***calculator_test_key_dp*** (with down payment support)
    - SK: ***calculator_test_key*** / ***calculator_test_key_dp*** (with down payment support)
  - in production environment:
    - you will receive it from the responsible person at HC after approval of your implementation
- `callback` – JS function that is called when the customer selects one of the offered payment options (`processCalcResult` in the example, see step 3).
- `debug` – enables debug mode (`app.debug = true`), which helps during implementation and troubleshooting.
- `isModal` – whether the calculator should be displayed in a modal window or rendered into the element you insert it into (see `appendChild` below).
- `hideHeader` – whether the calculator header (Home Credit logo, title and close button) should be hidden.
- `document.body.appendChild(app)` – determines where in the DOM the calculator is displayed. In the example, it is displayed in the `body` element.

```javascript
// helper function example
function showCalc() {
    let app = document.createElement('hc-calc');
    app.callback = processCalcResult;
    app.apiKey = 'calculator_test_key'; // example
    app.dataCalculatorBaseUrl = 'https://apicz-test.homecredit.cz/verdun-train/public/v1/calculator/';
    app.productSetCode = 'COCHCONL'; // example
    app.price = document.getElementById('price').value; // in minor units
    app.downPayment = 0; // in minor units
    app.fixDownPayment = true; // true = the customer cannot change the down payment
    app.language = 'cs-CZ'; // 'cs-CZ' or 'sk-SK'
    app.isModal = true; // true = display in a modal window
    app.hideHeader = false; // true = hide the calculator header
    document.body.appendChild(app); // where the calculator is mounted
}
```

### 3. Implement the function `processCalcResult(calcResult)`

The function processes the result from the calculator. It typically stores the data for later use and redirects the customer to the basket. Example of the `calcResult` object passed to the function as a parameter:

```javascript
function processCalcResult(calcResult) {
    console.log(calcResult);
    // store the values ...
    // go to basket ...
}

// calcResult object example:
{
    annualInterestRate: 19.97,
    creditAmount: 1300000, // in minor units
    creditTotalRepay: 1554000, // in minor units
    preferredDownPayment: 100000, // in minor units
    legalLine: "Každou žádost posuzujeme...",
    preferredInstallment: 129500, // in minor units
    productCode: "COCONL12",
    annualPercentageRate: 22,
    preferredMonths: 12
}
```

### 4. Load the calculator script

#### Option A – hosted by HC

Add a single line to the page header:

```html
<head>
    <script src="https://kalkulacka.cdn.homecredit.cz/app.js" defer></script>
</head>
```

- We recommend the `defer` attribute – the script is downloaded in the background and does not delay loading of the e-shop page.
- The address is permanent, **do not change it or copy the file to your server** – otherwise you lose automatic updates.
- The calculator adds the fonts (Source Sans 3) to the page itself. If the page already has them, they are not loaded again.

#### Option B – file on the e-shop's server

1. Download the current [`app.js`](https://github.com/homecreditcz/widget-calculator/blob/master/releases/app.js) (the list of versions is in [Releases](https://github.com/homecreditcz/widget-calculator/releases)) and upload it to your web server, e.g. `https://eshop.example.com/js/app.js`.
2. Add the fonts and the script to the page header (you choose the script path yourself):

```html
<head>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
    <script src="/js/app.js" defer></script>
</head>
```

> Each time a new calculator version is released, the `app.js` file on your server needs to be replaced with the new one.

## When Data Is Temporarily Unavailable

If the calculator fails to load the data for the calculation (e.g. during a connection outage), it does not display any calculation or continue button. The customer sees the message **"Kalkulačka je dočasně nedostupná."** ("The calculator is temporarily unavailable.") and the button **"Zkusit načíst znovu"** ("Try loading again"). Nothing needs to be handled on the e-shop's side – `processCalcResult` is not called in that case.

## Content Security Policy

If your e-shop sets the `Content-Security-Policy` header, you need to allow the following in it:

| Directive | What to allow | Why |
|---|---|---|
| `script-src` | `https://kalkulacka.cdn.homecredit.cz` (option A only) | calculator script |
| `connect-src` | domain from `dataCalculatorBaseUrl` (e.g. `https://api.homecredit.cz`) | installment data |
| `style-src` | `https://fonts.googleapis.com` | font definitions |
| `font-src` | `https://fonts.gstatic.com` | font files |

## Switching from Option B to Option A

If you already have the calculator deployed and keep `app.js` on your server, all you need to do is:

1. In `<script src="...">`, replace the path to your `app.js` with `https://kalkulacka.cdn.homecredit.cz/app.js` (ideally also add `defer`).
2. Remove `app.js` from your server.
3. Optionally remove the Google Fonts `<link>` elements from the header – the calculator loads them itself.

The button code, `showCalc()` and `processCalcResult()` **do not change**.
