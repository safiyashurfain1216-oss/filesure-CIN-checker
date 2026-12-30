# Explain CIN Checker  (2)

Source: https://chatgpt.com/share/6b34d858-16d0-83e8-a415-4ff583f04148

## Assistant

Exactly. **Filesure should not simply say “Valid” or “Invalid.”** It should show a clear result for every CIN or LLPIN entered, including what the identifier represents and which details can be decoded.

There is one important distinction: CIN contains information such as listing status, state, incorporation year and company classification. LLPIN does **not** encode all those details, so Filesure must not invent them. Those LLP details require an official record lookup.

## What Filesure should display

### 1\. If the user enters a CIN

For a correctly formatted CIN, display\:

| Field | What to show |
|--------|--------|
| Validation | Valid format / Invalid format |
| Entity type | Company |
| Listing status | Listed / Unlisted |
| State | State decoded from CIN |
| Year of incorporation | Year decoded from CIN |
| Company type | Public / Private / Government / other recognised classification |
| Industry code | Five-digit NIC code |
| Registration number | Last six digits |

If the CIN is invalid, show the **exact reason**, for example\:

- Incorrect length (must be 21 characters).
- Invalid listing character (must be L or U).
- Industry code must contain five digits.
- Invalid state code.
- Incorporation year must contain four digits.
- Invalid company classification code.
- Registration number must contain six digits.

### 2\. If the user enters an LLPIN

Display\:

| Field | What to show |
|--------|--------|
| Validation | Valid format / Invalid format |
| Entity type | Limited Liability Partnership (LLP) |
| LLPIN | Entered identifier |
| LLP name | Only if official records are available |
| State | Only if official records are available |
| Incorporation date/year | Only if official records are available |
| LLP status | Only if official records are available |

**Important\:** LLPIN is an identifier, not a code that carries the state, year or company type in separate character positions. Do not decode those details from the LLPIN. 

## 3\. The most important distinction

Filesure should have two separate checks\:

1. **Format validation\:** Does the entered identifier follow the correct structure?
2. **Official verification\:** Does that identifier match an actual record in the Ministry of Corporate Affairs (MCA) database?

A format-valid CIN or LLPIN must not automatically be labelled as an officially verified or active entity. MCA provides company and LLP master-data services for checking records. 

Official references\:

- 
- 

## 4\. How the final result should look

**Filesure result** (Valid format)

# Company

Illustrative CIN structure — not an official verification

`L17110MH1973PLC019786`

---

| Detail | Result |
|--------|--------|
| Listing status | Listed |
| Industry code | 17110 |
| State | Maharashtra |
| Incorporation year | 1973 |
| Company type | Public Limited Company |
| Registration number | 019786 |

(MCA verification not performed)

Format validation only. The actual company record and current status have not been checked.

**This is the behaviour we should build into Filesure.** We should also make invalid results explain the precise error instead of displaying only a red “Invalid” label.

The next step is to update your existing `script.js` so every result follows these rules, without breaking the working multi-entry checker.

## User

Recall last CONVO and build the features 
Such as 
If the if the company is valid or not, and if not exactly what is wrong companies or LLP listed or unlisted it state year of Corporation company type public Private one person Company government company. It should include all this features. Please make sure that HTML and JavaScript features all this and let me know the code of it.

## Assistant

Log in to view this content.Yes. I recalled our previous Filesure conversation. Your existing website already supports entering multiple CINs and LLPINs together, one per line. We will **keep that working feature** and upgrade the result so that every identifier gets its own detailed report.

The updated Filesure will have these features\:

1. Check whether the CIN or LLPIN has a correct format.
2. Explain exactly what is wrong when the format is incorrect.
3. Identify whether the identifier belongs to a Company or an LLP.
4. For CINs, decode listed/unlisted status, state, incorporation year, company type and registration number.
5. Recognise Public, Private, One Person Company and Government company classifications, along with other recognised CIN classifications.
6. For LLPINs, show the LLP identifier and explain which details cannot be decoded from the number.

The CIN structure is documented in MCA's data metadata. The first character indicates listing status, and the other sections encode industry, state, year, company classification and registration number. 

**One important limitation\:** this version checks the identifier's format and decodes its structure. It does not connect to MCA's live database, so it cannot confirm that a company actually exists, is active, or is currently listed. We must label that honestly.

## Step 1 — Update your `index.html`

Open `index.html` in VS Code.

Find your existing checker section and results section. Replace those two sections with this code. Keep your existing header, hero, information sections, footer and CSS.



```html

<!-- FILESURE CIN & LLPIN CHECKER -->
<section class="checker-section" id="checker">
    <div class="section-heading">
        <span class="eyebrow">SMART IDENTIFIER CHECKER</span>
        <h2>Verify CIN & LLPIN</h2>
        <p>Enter one or multiple company or LLP identification numbers.</p>
    </div>

    <div class="checker-card">
        <div class="input-header">
            <label for="registrationInput">
                Enter CIN or LLPIN
            </label>
            <span class="input-tag">Multiple entries supported</span>
        </div>

        <textarea
            id="registrationInput"
            rows="6"
            placeholder="Example:&#10;U74140DL2020PTC123456&#10;AAB-1234"
        ></textarea>

        <div class="input-hints">
            Enter one identifier per line. Spaces around entries are ignored.
        </div>

        <p id="inputError" class="input-error" role="alert"></p>

        <div class="action-buttons">
            <button id="checkButton" class="primary-button" type="button">
                Check Identifiers
            </button>

            <button id="clearButton" class="secondary-button" type="button">
                Clear All
            </button>
        </div>
    </div>
</section>

<!-- RESULTS -->
<section class="results-section" id="resultsContainer">
    <div class="section-heading">
        <span class="eyebrow">ANALYSIS REPORT</span>
        <h2>Verification Results</h2>
        <p>Detailed information for every identifier you enter.</p>
    </div>

    <div class="summary-grid">
        <div class="summary-card">
            <span>Total Entries</span>
            <h3 id="totalCount">0</h3>
        </div>

        <div class="summary-card">
            <span>Valid Formats</span>
            <h3 id="validCount">0</h3>
        </div>

        <div class="summary-card">
            <span>Invalid Formats</span>
            <h3 id="invalidCount">0</h3>
        </div>
    </div>

    <div id="results">
        <div class="empty-results">
            <p>Your results will appear here after checking.</p>
        </div>
    </div>

    <p class="results-disclaimer">
        Note: Filesure checks identifier formats and decodes CIN information.
        It does not independently verify company registration, current
        operational status or live stock-exchange listing status.
        Always confirm official details through MCA records.
    </p>
</section>
```



## Step 2 — Replace your `script.js`

Open `script.js`\.

Select all the old JavaScript and replace it with the complete code below. This version preserves multiple entries, separate result cards, counters and the Clear All button.

```javascript

/* ==========================================
   FILESURE - CIN & LLPIN CHECKER
   Format validation and CIN decoding
========================================== */

/* 1. INDIAN STATE AND UNION TERRITORY CODES */

const stateCodes = {
    AN: "Andaman and Nicobar Islands",
    AP: "Andhra Pradesh",
    AR: "Arunachal Pradesh",
    AS: "Assam",
    BR: "Bihar",
    CH: "Chandigarh",
    CG: "Chhattisgarh",
    DD: "Dadra and Nagar Haveli and Daman and Diu",
    DL: "Delhi",
    DN: "Dadra and Nagar Haveli",
    GA: "Goa",
    GJ: "Gujarat",
    HR: "Haryana",
    HP: "Himachal Pradesh",
    JK: "Jammu and Kashmir",
    JH: "Jharkhand",
    KA: "Karnataka",
    KL: "Kerala",
    LA: "Ladakh",
    LD: "Lakshadweep",
    MP: "Madhya Pradesh",
    MH: "Maharashtra",
    MN: "Manipur",
    ML: "Meghalaya",
    MZ: "Mizoram",
    NL: "Nagaland",
    OD: "Odisha",
    OR: "Odisha (legacy code)",
    PB: "Punjab",
    PY: "Puducherry",
    RJ: "Rajasthan",
    SK: "Sikkim",
    TN: "Tamil Nadu",
    TS: "Telangana",
    TR: "Tripura",
    UP: "Uttar Pradesh",
    UK: "Uttarakhand",
    WB: "West Bengal"
};

/* 2. COMPANY CLASSIFICATION CODES */

const companyTypes = {
    PLC: "Public Limited Company",
    PTC: "Private Limited Company",
    OPC: "One Person Company",

    GOI: "Union Government Company",
    SGC: "State Government Company",

    FLC: "Public Limited Foreign Company",
    FTC: "Private Limited Foreign Company",

    NPL: "Section 8 / Non-Profit Company",

    ULL: "Unlimited Liability Public Company",
    ULT: "Unlimited Liability Private Company",

    GAP: "Guarantee and Association Public Company",
    GAT: "Guarantee and Association Private Company"
};

/* 3. GET HTML ELEMENTS */

const registrationInput =
    document.getElementById("registrationInput");

const checkButton =
    document.getElementById("checkButton");

const clearButton =
    document.getElementById("clearButton");

const inputError =
    document.getElementById("inputError");

const results =
    document.getElementById("results");

const totalCount =
    document.getElementById("totalCount");

const validCount =
    document.getElementById("validCount");

const invalidCount =
    document.getElementById("invalidCount");

/* 4. IDENTIFY CIN OR LLPIN */

function identifyNumber(value) {

    const cleaned = value.replace(/\s/g, "").toUpperCase();

    if (/^[LU][A-Z0-9]{20}$/.test(cleaned)) {
        return "CIN";
    }

    if (/^[A-Z]{3}-?\d{4}$/.test(cleaned)) {
        return "LLPIN";
    }

    // Recognise malformed inputs to provide useful errors.
    if (/^[LU]/.test(cleaned) || cleaned.length === 21) {
        return "CIN";
    }

    if (/^[A-Z]{1,3}-?\d/.test(cleaned) ||
        /^[A-Z]{3}/.test(cleaned)) {
        return "LLPIN";
    }

    return "UNKNOWN";
}

/* 5. CIN VALIDATION AND DECODING */

function validateCIN(cin) {

    const errors = [];

    const value = cin.replace(/\s/g, "").toUpperCase();

    if (value.length !== 21) {
        errors.push(
            `Incorrect length: CIN must contain exactly 21 characters. You entered ${value.length}.`
        );
    }

    if (value.length >= 1 && !/^[LU]$/.test(value[0])) {
        errors.push(
            "Invalid listing character. The first character must be L (Listed) or U (Unlisted)."
        );
    }

    if (value.length >= 6 && !/^\d{5}$/.test(value.substring(1, 6))) {
        errors.push(
            "Invalid industry code. Characters 2 to 6 must contain five digits."
        );
    }

    const state = value.substring(6, 8);

    if (value.length >= 8 && !stateCodes[state]) {
        errors.push(
            `Invalid state code: '${state}'. It is not recognised in the current state-code list.`
        );
    }

    const year = value.substring(8, 12);
    const currentYear = new Date().getFullYear();

    if (value.length >= 12) {

        if (!/^\d{4}$/.test(year)) {
            errors.push(
                "Invalid incorporation year. Characters 9 to 12 must contain four digits."
            );
        } else if (Number(year) < 1857 || Number(year) > currentYear) {
            errors.push(
                `Unreasonable incorporation year: ${year}.`
            );
        }
    }

    const typeCode = value.substring(12, 15);

    if (value.length >= 15 &&
        !/^[A-Z]{3}$/.test(typeCode)) {

        errors.push(
            "Invalid company classification. Characters 13 to 15 must contain three letters."
        );

    } else if (value.length >= 15 && !companyTypes[typeCode]) {

        errors.push(
            `Unrecognised company classification code: ${typeCode}.`
        );
    }

    if (value.length >= 21 &&
        !/^\d{6}$/.test(value.substring(15, 21))) {

        errors.push(
            "Invalid registration number. The last six characters must be digits."
        );
    }

    if (errors.length > 0) {
        return {
            valid: false,
            type: "CIN",
            value,
            errors
        };
    }

    return {
        valid: true,
        type: "CIN",
        value,

        listingStatus:
            value[0] === "L" ? "Listed" : "Unlisted",

        industryCode:
            value.substring(1, 6),

        state:
            stateCodes[state],

        stateCode:
            state,

        incorporationYear:
            year,

        companyType:
            companyTypes[typeCode],

        classificationCode:
            typeCode,

        registrationNumber:
            value.substring(15, 21)
    };
}

/* 6. LLPIN VALIDATION */

function validateLLPIN(llpin) {

    const value = llpin.toUpperCase();

    const errors = [];

    // Hyphen is optional, but if present it must
    // appear after the first three letters.

    if (!/^[A-Z]{3}-?\d{4}$/.test(value)) {

        if (value.length !== 7 && value.length !== 8) {
            errors.push(
                "Incorrect length. LLPIN must contain seven characters, excluding an optional hyphen."
            );
        }

        if (!/^[A-Z]{3}/.test(value)) {
            errors.push(
                "Invalid LLP prefix. The first three characters must be letters."
            );
        }

        if (/^[A-Z]{3}-/.test(value) &&
            !/^[A-Z]{3}-\d{4}$/.test(value)) {

            errors.push(
                "Invalid LLPIN ending. Four digits must follow the hyphen."
            );

        } else if (/^[A-Z]{3}(?!-)\w*$/.test(value) &&
                   !/^[A-Z]{3}\d{4}$/.test(value)) {

            errors.push(
                "Invalid LLPIN ending. The final four characters must be digits."
            );
        }

        if (errors.length === 0) {
            errors.push(
                "Incorrect LLPIN format. Expected format: ABC-1234 or ABC1234."
            );
        }

        return {
            valid: false,
            type: "LLPIN",
            value,
            errors
        };
    }

    return {
        valid: true,
        type: "LLPIN",
        value,
        formattedValue: value.replace(
            /^([A-Z]{3})(\d{4})$/,
            "$1-$2"
        ),
        entityType: "Limited Liability Partnership"
    };
}

/* 7. CREATE A RESULT DETAIL */

function createDetail(container, label, value) {

    const detail = document.createElement("div");
    detail.className = "result-detail";

    const heading = document.createElement("span");
    heading.className = "detail-label";
    heading.textContent = label;

    const content = document.createElement("strong");
    content.className = "detail-value";
    content.textContent = value;

    detail.appendChild(heading);
    detail.appendChild(content);

    container.appendChild(detail);
}

/* 8. DISPLAY A RESULT CARD */

function displayResult(result) {

    const card = document.createElement("div");
    card.className = result.valid
        ? "result-card valid-result"
        : "result-card invalid-result";

    const header = document.createElement("div");
    header.className = "result-card-header";

    const title = document.createElement("h3");
    title.textContent =
        result.type === "UNKNOWN"
            ? "Unidentified Identifier"
            : result.type === "CIN"
                ? "Company Identification Number"
                : "LLP Identification Number";

    const badge = document.createElement("span");
    badge.className = result.valid
        ? "result-badge valid-badge"
        : "result-badge invalid-badge";

    badge.textContent = result.valid
        ? "Valid Format"
        : "Invalid Format";

    header.appendChild(title);
    header.appendChild(badge);

    card.appendChild(header);

    const number = document.createElement("p");
    number.className = "result-number";
    number.textContent = result.value;

    card.appendChild(number);

    const details = document.createElement("div");
    details.className = "result-details";

    // INVALID RESULT

    if (!result.valid) {

        createDetail(
            details,
            "Entity identification",
            result.type === "UNKNOWN"
                ? "Could not identify as CIN or LLPIN"
                : result.type === "CIN"
                    ? "Company"
                    : "Limited Liability Partnership"
        );

        const errorHeading = document.createElement("h4");
        errorHeading.textContent = "What is wrong?";
        details.appendChild(errorHeading);

        const errorList = document.createElement("ul");
        errorList.className = "error-list";

        result.errors.forEach(error => {

            const item = document.createElement("li");
            item.textContent = error;
            errorList.appendChild(item);

        });

        details.appendChild(errorList);

        card.appendChild(details);
        results.appendChild(card);
        return;
    }

    // VALID CIN RESULT

    if (result.type === "CIN") {

        createDetail(details, "Entity type", "Company");

        createDetail(
            details,
            "Listing status",
            result.listingStatus
        );

        createDetail(
            details,
            "Industry code",
            result.industryCode
        );

        createDetail(
            details,
            "State",
            result.state
        );

        createDetail(
            details,
            "State code",
            result.stateCode
        );

        createDetail(
            details,
            "Year of incorporation",
            result.incorporationYear
        );

        createDetail(
            details,
            "Company type",
            result.companyType
        );

        createDetail(
            details,
            "Classification code",
            result.classificationCode
        );

        createDetail(
            details,
            "ROC registration number",
            result.registrationNumber
        );

        createDetail(
            details,
            "Official MCA verification",
            "Not performed"
        );

    }

    // VALID LLPIN RESULT

    if (result.type === "LLPIN") {

        createDetail(
            details,
            "Entity type",
            "Limited Liability Partnership (LLP)"
        );

        createDetail(
            details,
            "Formatted LLPIN",
            result.formattedValue
        );

        createDetail(
            details,
            "Identifier format",
            "Valid format"
        );

        createDetail(
            details,
            "Listing status",
            "Not applicable to LLPIN"
        );

        createDetail(
            details,
            "State",
            "Not encoded in LLPIN"
        );

        createDetail(
            details,
            "Year of incorporation",
            "Not encoded in LLPIN"
        );

        createDetail(
            details,
            "LLP name and current status",
            "Requires official MCA record lookup"
        );

        createDetail(
            details,
            "Official MCA verification",
            "Not performed"
        );
    }

    card.appendChild(details);

    const note = document.createElement("p");
    note.className = "verification-note";

    note.textContent =
        "This result confirms the identifier's format only. It does not confirm that the entity is registered, active or officially listed.";

    card.appendChild(note);

    results.appendChild(card);
}

/* 9. CHECK ALL ENTRIES */

function checkRegistrations() {

    inputError.textContent = "";
    results.innerHTML = "";

    const entries = registrationInput.value
        .split(/\n/)
        .map(item => item.trim().replace(/\s/g, ""))
        .filter(item => item !== "");

    if (entries.length === 0) {
        inputError.textContent =
            "Please enter at least one CIN or LLPIN.";
        return;
    }

    if (entries.length > 100) {
        inputError.textContent =
            "You can check a maximum of 100 identifiers at a time.";
        return;
    }

    let valid = 0;
    let invalid = 0;

    entries.forEach(entry => {

        const type = identifyNumber(entry);

        let result;

        if (type === "CIN") {
            result = validateCIN(entry);

        } else if (type === "LLPIN") {
            result = validateLLPIN(
                entry.replace(/\s/g, "")
            );

        } else {
            result = {
                valid: false,
                type: "UNKNOWN",
                value: entry,
                errors: [
                    "Unrecognised identifier. Enter a CIN or LLPIN in the correct format."
                ]
            };
        }

        if (result.valid) {
            valid++;
        } else {
            invalid++;
        }

        displayResult(result);
    });

    totalCount.textContent = entries.length;
    validCount.textContent = valid;
    invalidCount.textContent = invalid;

    document.getElementById("resultsContainer")
        .scrollIntoView({
            behavior: "smooth",
            block: "start"
        });
}

/* 10. CLEAR ALL */

function clearAll() {

    registrationInput.value = "";

    results.innerHTML = `
        <div class="empty-results">
            <p>Your results will appear here after checking.</p>
        </div>
    `;

    totalCount.textContent = "0";
    validCount.textContent = "0";
    invalidCount.textContent = "0";

    inputError.textContent = "";
}

/* 11. BUTTON EVENTS */

checkButton.addEventListener(
    "click",
    checkRegistrations
);

clearButton.addEventListener(
    "click",
    clearAll
);
```

## Step 3 — Add styling for the detailed result cards

Open `style.css`\. Go to the bottom and paste this additional CSS. It gives the new result details a clean layout and makes errors easier to read.



```css

/* FILESURE DETAILED RESULT CARDS */

.result-card {
    background: #fff7fb;
    border: 1px solid #f1c6dc;
    border-radius: 16px;
    padding: 22px;
    margin: 20px 0;
    color: #40152d;
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 12px;
}

.result-card-header h3 {
    margin: 0;
    color: #58143c;
}

.result-number {
    font-weight: 700;
    letter-spacing: 1px;
    overflow-wrap: anywhere;
}

.result-badge {
    padding: 7px 12px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: 700;
}

.valid-badge {
    color: #176b43;
    background: #d9f5e5;
}

.invalid-badge {
    color: #a51d3d;
    background: #ffe0e8;
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
    margin-top: 18px;
}

.result-detail {
    background: #ffffff;
    border: 1px solid #f3dce8;
    border-radius: 10px;
    padding: 13px;
    min-width: 0;
}

.detail-label {
    display: block;
    font-size: 12px;
    color: #8a5470;
    margin-bottom: 6px;
}

.detail-value {
    display: block;
    color: #45132f;
    overflow-wrap: anywhere;
}

.error-list {
    color: #a51d3d;
    padding-left: 22px;
    line-height: 1.8;
}

.verification-note {
    margin-top: 18px;
    padding: 12px;
    background: #fff0f5;
    border-left: 3px solid #d94683;
    border-radius: 6px;
    font-size: 13px;
    line-height: 1.6;
}

@media (max-width: 600px) {
    .result-details {
        grid-template-columns: 1fr;
    }

    .result-card {
        padding: 16px;
    }
}
```



## Step 4 — Check your HTML script connection

At the bottom of `index.html`, make sure you have\:



```html
<script src="script.js"></script>
</body>
</html>
```



Do not put `</script>` inside the separate `script.js` file.

## Step 5 — Test Filesure

Save all three files (`Ctrl + S`\) and refresh your website.

Try these examples, one test at a time.

**Test 1: CIN and LLPIN together**



```text
U74140DL2020PTC123456
AAB-1234
```



Expected result\:

- Total entries: 2
- Valid formats: 2
- Invalid formats: 0
- First result: Company, Unlisted, Delhi, 2020, Private Limited Company.
- Second result: Limited Liability Partnership, valid format; state and year require MCA lookup.

These are illustrative format examples, not confirmed real company records.

**Test 2: Incorrect identifiers**



```text
L17110MH19PLC019786
AB12-XYZ
```



Expected result\:

- Total entries: 2
- Valid formats: 0
- Invalid formats: 2
- Each result should explain the specific format errors.

**Test 3: Government company classification**



```text
U12345KA2020GOI123456
```



Expected result: Government Company (Union Government classification), Karnataka, 2020, Unlisted.

Again, this is a structural example, not a verified entity.

## What the website can and cannot verify

| Feature | Implemented? |
|--------|--------|
| CIN format validation | Yes |
| LLPIN format validation | Yes |
| Exact format error messages | Yes |
| Company vs LLP identification | Yes |
| Listed / unlisted decoding | Yes |
| State decoding | Yes |
| Incorporation year decoding | Yes |
| Public / Private classification | Yes |
| One Person Company classification | Yes |
| Government company classification | Yes |
| Multiple identifiers together | Yes |
| Official MCA registration verification | Not yet |
| Live company name and active status | Not yet |

One technical detail: the classification list is a recognised-code lookup, not a complete guarantee that every historical or unusual CIN classification is covered. The state and industry codes should also be checked against authoritative reference data before presenting the checker as a definitive validator.

For the official verification stage, use the  and its company master-data information. 

**Now test the two examples and send me a screenshot of the result.** I can then check whether the individual result cards, error explanations and counters are displaying correctly before we move to official MCA verification.

## User

I have changed the code for script and style 
GIVE ME ONE CODE WHICH INCLUDES WHATVER U HAVE MENTIONED IN THE HTML CODE 
One complete code with all the features

## Assistant

Log in to view this content.Got it. You want **one complete `index.html` file** containing the entire Filesure website, including the HTML, CSS and JavaScript. You should not have to paste separate code into three files.

### What to do

1. Open VS Code.
2. Open your `index.html` file.
3. Select all the existing code and delete it.
4. Paste the complete code below.
5. Save using `Ctrl + S`\.
6. Open or refresh your website.

You can keep your existing `style.css` and `script.js` files, but this HTML will no longer depend on them.

## Complete Filesure website

```html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Filesure helps check Indian Company Identification Numbers (CIN) and LLP Identification Numbers (LLPIN).">
<title>Filesure | CIN & LLPIN Checker</title>

<style>
:root {
    --pink: #ec4899;
    --dark-pink: #a21caf;
    --burgundy: #42102e;
    --background: #fff5fa;
    --white: #ffffff;
    --text: #321528;
    --muted: #80677a;
    --border: #f0c9dc;
    --green: #15803d;
    --red: #be123c;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: var(--background);
    color: var(--text);
    line-height: 1.6;
}

button, textarea {
    font: inherit;
}

.header {
    background: var(--burgundy);
    color: white;
    padding: 18px 7%;
    position: sticky;
    top: 0;
    z-index: 10;
}

.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: 1px;
}

.logo span {
    color: #f9a8d4;
}

.navigation {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.navigation a {
    text-decoration: none;
    color: white;
    font-size: 14px;
}

.navigation a:hover {
    color: #f9a8d4;
}

.hero {
    background: linear-gradient(130deg, #4a1034, #94145f, #e43d91);
    color: white;
    padding: 90px 8%;
    display: grid;
    grid-template-columns: 1.4fr 0.8fr;
    align-items: center;
    gap: 40px;
}

.eyebrow {
    color: #db2777;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 2px;
    margin-bottom: 12px;
    display: block;
}

.hero .eyebrow {
    color: #fbcfe8;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 58px);
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #f9a8d4;
}

.hero p {
    color: #fce7f3;
    max-width: 570px;
    margin-bottom: 25px;
}

.primary-button, .secondary-button {
    border: none;
    padding: 13px 23px;
    border-radius: 9px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.2s;
}

.primary-button {
    background: linear-gradient(120deg, #ec4899, #be185d);
    color: white;
}

.primary-button:hover {
    transform: translateY(-2px);
    filter: brightness(1.08);
}

.secondary-button {
    background: #fce7f3;
    color: var(--burgundy);
}

.secondary-button:hover {
    background: #fbcfe8;
}

.hero-card {
    background: rgba(255,255,255,0.12);
    border: 1px solid rgba(255,255,255,0.3);
    border-radius: 20px;
    padding: 30px;
    backdrop-filter: blur(10px);
}

.hero-card h2 {
    font-size: 25px;
    margin-bottom: 15px;
}

.hero-card p {
    margin: 0;
}

.hero-icon {
    font-size: 48px;
    margin-bottom: 15px;
}

section {
    padding: 65px 8%;
}

.section-heading {
    text-align: center;
    margin-bottom: 35px;
}

.section-heading h2 {
    color: var(--burgundy);
    font-size: clamp(27px, 4vw, 36px);
    margin-bottom: 10px;
}

.section-heading p {
    color: var(--muted);
}

.checker-section {
    background: #fff0f7;
}

.checker-card {
    max-width: 850px;
    margin: auto;
    background: white;
    border: 1px solid var(--border);
    padding: 30px;
    border-radius: 18px;
    box-shadow: 0 15px 45px rgba(116, 25, 76, 0.09);
}

.input-header {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    flex-wrap: wrap;
    align-items: center;
    margin-bottom: 12px;
}

.input-header label {
    font-weight: bold;
}

.input-tag {
    color: #a21caf;
    background: #fce7f3;
    padding: 5px 10px;
    border-radius: 20px;
    font-size: 12px;
}

textarea {
    width: 100%;
    min-height: 155px;
    padding: 16px;
    resize: vertical;
    border: 1px solid #e8b8d0;
    border-radius: 10px;
    outline: none;
    color: var(--text);
    background: #fffafd;
}

textarea:focus {
    border-color: var(--pink);
    box-shadow: 0 0 0 3px rgba(236,72,153,0.12);
}

.input-hints {
    font-size: 12px;
    color: var(--muted);
    margin: 10px 0 15px;
}

.input-error {
    color: var(--red);
    font-size: 13px;
    margin-bottom: 10px;
}

.action-buttons {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.results-section {
    background: #fff8fc;
}

.summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
    max-width: 900px;
    margin: 0 auto 30px;
}

.summary-card {
    background: white;
    border: 1px solid var(--border);
    padding: 22px;
    border-radius: 13px;
    text-align: center;
}

.summary-card span {
    font-size: 13px;
    color: var(--muted);
}

.summary-card h3 {
    font-size: 30px;
    color: var(--dark-pink);
    margin-top: 5px;
}

#results {
    max-width: 950px;
    margin: auto;
}

.empty-results {
    padding: 35px;
    text-align: center;
    border: 1px dashed #dba4c1;
    border-radius: 14px;
    color: var(--muted);
}

.result-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 23px;
    margin-bottom: 20px;
    box-shadow: 0 7px 22px rgba(116,25,76,0.05);
}

.valid-result {
    border-left: 5px solid var(--green);
}

.invalid-result {
    border-left: 5px solid var(--red);
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
}

.result-card-header h3 {
    font-size: 17px;
    color: var(--burgundy);
}

.result-badge {
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.valid-badge {
    color: var(--green);
    background: #dcfce7;
}

.invalid-badge {
    color: var(--red);
    background: #ffe4e6;
}

.result-number {
    font-weight: bold;
    letter-spacing: 1px;
    overflow-wrap: anywhere;
    margin: 12px 0;
    color: #a21caf;
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, minmax(0,1fr));
    gap: 12px;
    margin-top: 18px;
}

.result-detail {
    padding: 13px;
    border-radius: 9px;
    background: #fff5fa;
    border: 1px solid #f5dce9;
    min-width: 0;
}

.detail-label {
    display: block;
    color: var(--muted);
    font-size: 12px;
    margin-bottom: 5px;
}

.detail-value {
    display: block;
    overflow-wrap: anywhere;
    color: var(--burgundy);
    font-size: 14px;
}

.error-heading {
    margin-top: 18px;
    color: var(--red);
}

.error-list {
    padding-left: 22px;
    margin-top: 10px;
    color: var(--red);
    font-size: 14px;
}

.error-list li {
    margin-bottom: 7px;
}

.verification-note {
    margin-top: 18px;
    padding: 12px;
    border-radius: 8px;
    background: #fff0f5;
    border-left: 3px solid var(--pink);
    font-size: 12px;
    color: #75405b;
}

.results-disclaimer {
    max-width: 950px;
    margin: 25px auto 0;
    font-size: 12px;
    color: var(--muted);
    text-align: center;
}

.steps-grid, .information-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.step-card, .information-card {
    background: white;
    border: 1px solid var(--border);
    padding: 25px;
    border-radius: 14px;
}

.step-number {
    display: inline-grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: #fce7f3;
    color: #a21caf;
    font-weight: bold;
    margin-bottom: 15px;
}

.step-card h3, .information-card h3 {
    color: var(--burgundy);
    margin-bottom: 10px;
}

.step-card p, .information-card p {
    color: var(--muted);
    font-size: 14px;
}

.faq-list {
    max-width: 800px;
    margin: auto;
}

.faq-item {
    padding: 20px;
    background: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    margin-bottom: 12px;
}

.faq-item h3 {
    font-size: 16px;
    color: var(--burgundy);
    margin-bottom: 7px;
}

.faq-item p {
    font-size: 14px;
    color: var(--muted);
}

.footer {
    background: var(--burgundy);
    color: white;
    padding: 35px 8%;
    text-align: center;
}

.footer p {
    color: #fbcfe8;
    font-size: 13px;
    margin-top: 8px;
}

@media(max-width: 750px) {
    .hero {
        grid-template-columns: 1fr;
        padding: 65px 7%;
    }

    .navigation {
        gap: 12px;
        font-size: 12px;
    }

    .summary-grid {
        grid-template-columns: 1fr;
    }

    .steps-grid, .information-grid {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 500px) {
    .header {
        padding: 15px 5%;
    }

    .navbar {
        align-items: flex-start;
        flex-direction: column;
    }

    section {
        padding: 48px 5%;
    }

    .checker-card {
        padding: 18px;
    }

    .result-details {
        grid-template-columns: 1fr;
    }

    .action-buttons button {
        width: 100%;
    }
}
</style>
</head>

<body>

<header class="header">
    <nav class="navbar">
        <div class="logo">File<span>sure.</span></div>
        <div class="navigation">
            <a href="#home">Home</a>
            <a href="#checker">Checker</a>
            <a href="#about">About</a>
            <a href="#faq">FAQ</a>
        </div>
    </nav>
</header>

<main>

<section class="hero" id="home">
    <div>
        <span class="eyebrow">SMART BUSINESS IDENTIFICATION</span>
        <h1>Verify with <span>confidence.</span></h1>
        <p>
            A simple way to validate the format of Indian Company
            Identification Numbers and LLP Identification Numbers.
            Understand the details encoded in your identifier.
        </p>
        <a href="#checker">
            <button class="primary-button" type="button">Start Checking</button>
        </a>
    </div>

    <div class="hero-card">
        <div class="hero-icon">✦</div>
        <h2>Filesure Checker</h2>
        <p>
            Check CIN and LLPIN formats, identify errors and
            decode available company information in seconds.
        </p>
    </div>
</section>

<section class="checker-section" id="checker">
    <div class="section-heading">
        <span class="eyebrow">IDENTIFIER VALIDATION</span>
        <h2>Check Your CIN or LLPIN</h2>
        <p>Enter one or more identifiers, one per line.</p>
    </div>

    <div class="checker-card">
        <div class="input-header">
            <label for="registrationInput">Enter CIN or LLPIN</label>
            <span class="input-tag">Multiple entries supported</span>
        </div>

        <textarea id="registrationInput"
            placeholder="Enter CIN or LLPIN here&#10;Example: U74140DL2020PTC123456&#10;AAB-1234"></textarea>

        <div class="input-hints">
            Enter each identifier on a separate line.
        </div>

        <p id="inputError" class="input-error" role="alert"></p>

        <div class="action-buttons">
            <button id="checkButton" class="primary-button" type="button">
                Check Identifiers
            </button>
            <button id="clearButton" class="secondary-button" type="button">
                Clear All
            </button>
        </div>
    </div>
</section>

<section class="results-section" id="resultsContainer">
    <div class="section-heading">
        <span class="eyebrow">YOUR REPORT</span>
        <h2>Verification Results</h2>
        <p>Detailed results for each entered identifier.</p>
    </div>

    <div class="summary-grid">
        <div class="summary-card">
            <span>Total Entries</span>
            <h3 id="totalCount">0</h3>
        </div>
        <div class="summary-card">
            <span>Valid Formats</span>
            <h3 id="validCount">0</h3>
        </div>
        <div class="summary-card">
            <span>Invalid Formats</span>
            <h3 id="invalidCount">0</h3>
        </div>
    </div>

    <div id="results">
        <div class="empty-results">
            Your results will appear here after checking.
        </div>
    </div>

    <p class="results-disclaimer">
        Filesure performs structural format validation and CIN decoding.
        It does not independently confirm MCA registration, company existence,
        active status or current stock-exchange listing.
    </p>
</section>

<section id="about">
    <div class="section-heading">
        <span class="eyebrow">HOW IT WORKS</span>
        <h2>Simple. Clear. Informative.</h2>
        <p>Understand how Filesure processes your identifiers.</p>
    </div>

    <div class="steps-grid">
        <div class="step-card">
            <span class="step-number">01</span>
            <h3>Enter Identifier</h3>
            <p>Paste your CIN or LLPIN in the checker.</p>
        </div>

        <div class="step-card">
            <span class="step-number">02</span>
            <h3>Validate Format</h3>
            <p>The checker examines the identifier structure and its characters.</p>
        </div>

        <div class="step-card">
            <span class="step-number">03</span>
            <h3>View Results</h3>
            <p>See decoded CIN details or exact format errors.</p>
        </div>
    </div>
</section>

<section>
    <div class="section-heading">
        <span class="eyebrow">KNOW THE DIFFERENCE</span>
        <h2>CIN vs LLPIN</h2>
    </div>

    <div class="information-grid">
        <div class="information-card">
            <h3>Company CIN</h3>
            <p>
                A 21-character Corporate Identity Number. Its structure
                encodes listing character, industry code, state,
                incorporation year, company classification and
                registration number.
            </p>
        </div>

        <div class="information-card">
            <h3>LLP Identification Number</h3>
            <p>
                An identifier assigned to a Limited Liability Partnership.
                State, incorporation year and LLP status are not decoded
                from its characters by this checker.
            </p>
        </div>

        <div class="information-card">
            <h3>Official Verification</h3>
            <p>
                A format-valid identifier does not prove registration,
                legal existence or active status. Confirm these details
                through official MCA records.
            </p>
        </div>
    </div>
</section>

<section id="faq">
    <div class="section-heading">
        <span class="eyebrow">NEED TO KNOW</span>
        <h2>Frequently Asked Questions</h2>
    </div>

    <div class="faq-list">
        <div class="faq-item">
            <h3>What is a CIN?</h3>
            <p>
                CIN stands for Corporate Identity Number. It is a
                unique identifier assigned to companies registered
                under the Ministry of Corporate Affairs.
            </p>
        </div>

        <div class="faq-item">
            <h3>What is an LLPIN?</h3>
            <p>
                LLPIN stands for Limited Liability Partnership
                Identification Number.
            </p>
        </div>

        <div class="faq-item">
            <h3>Does a valid format mean the company is genuine?</h3>
            <p>
                No. Format validation only checks the identifier's
                structure. Official records must be checked to
                establish the entity's registration and current status.
            </p>
        </div>

        <div class="faq-item">
            <h3>Can I check multiple identifiers?</h3>
            <p>
                Yes. Enter each CIN or LLPIN on a separate line.
                Filesure processes up to 100 entries at once.
            </p>
        </div>
    </div>
</section>

</main>

<footer class="footer">
    <div class="logo">File<span>sure.</span></div>
    <p>Verify with confidence.</p>
    <p>© 2026 Filesure. Identifier format checker.</p>
</footer>

<script>

/* ==========================================
   FILESURE VALIDATION ENGINE
========================================== */

const stateCodes = {
    AN:"Andaman and Nicobar Islands",
    AP:"Andhra Pradesh",
    AR:"Arunachal Pradesh",
    AS:"Assam",
    BR:"Bihar",
    CH:"Chandigarh",
    CG:"Chhattisgarh",
    DD:"Dadra and Nagar Haveli and Daman and Diu",
    DL:"Delhi",
    GA:"Goa",
    GJ:"Gujarat",
    HR:"Haryana",
    HP:"Himachal Pradesh",
    JK:"Jammu and Kashmir",
    JH:"Jharkhand",
    KA:"Karnataka",
    KL:"Kerala",
    LA:"Ladakh",
    LD:"Lakshadweep",
    MP:"Madhya Pradesh",
    MH:"Maharashtra",
    MN:"Manipur",
    ML:"Meghalaya",
    MZ:"Mizoram",
    NL:"Nagaland",
    OD:"Odisha",
    OR:"Odisha (legacy code)",
    PB:"Punjab",
    PY:"Puducherry",
    RJ:"Rajasthan",
    SK:"Sikkim",
    TN:"Tamil Nadu",
    TS:"Telangana",
    TR:"Tripura",
    UP:"Uttar Pradesh",
    UK:"Uttarakhand",
    WB:"West Bengal"
};

const companyTypes = {
    PLC:"Public Limited Company",
    PTC:"Private Limited Company",
    OPC:"One Person Company",
    GOI:"Union Government Company",
    SGC:"State Government Company",
    FLC:"Public Limited Foreign Company",
    FTC:"Private Limited Foreign Company",
    NPL:"Section 8 / Non-Profit Company",
    ULL:"Unlimited Liability Public Company",
    ULT:"Unlimited Liability Private Company",
    GAP:"Guarantee and Association Public Company",
    GAT:"Guarantee and Association Private Company"
};

const input = document.getElementById("registrationInput");
const checkButton = document.getElementById("checkButton");
const clearButton = document.getElementById("clearButton");
const inputError = document.getElementById("inputError");
const results = document.getElementById("results");

function identifyNumber(value) {
    const clean = value.replace(/\s/g,"").toUpperCase();

    if (/^[LU][A-Z0-9]{20}$/.test(clean)) return "CIN";

    if (/^[A-Z]{3}-?\d{4}$/.test(clean)) return "LLPIN";

    if (/^[LU]/.test(clean) || clean.length === 21) return "CIN";

    if (/^[A-Z]{1,3}-?\d/.test(clean) || /^[A-Z]{3}/.test(clean)) {
        return "LLPIN";
    }

    return "UNKNOWN";
}

function validateCIN(value) {
    const cin = value.replace(/\s/g,"").toUpperCase();
    const errors = [];

    if (cin.length !== 21) {
        errors.push(`CIN must contain exactly 21 characters. You entered ${cin.length}.`);
    }

    if (!/^[LU]/.test(cin)) {
        errors.push("The first character must be L (Listed) or U (Unlisted).");
    }

    if (cin.length >= 6 && !/^\d{5}$/.test(cin.substring(1,6))) {
        errors.push("Characters 2–6 must be a five-digit industry code.");
    }

    const state = cin.substring(6,8);

    if (cin.length >= 8 && !stateCodes[state]) {
        errors.push(`Invalid state code: ${state}.`);
    }

    const year = cin.substring(8,12);

    if (cin.length >= 12) {
        if (!/^\d{4}$/.test(year)) {
            errors.push("Characters 9–12 must be a four-digit incorporation year.");
        } else if (Number(year) < 1857 || Number(year) > new Date().getFullYear()) {
            errors.push("The incorporation year is outside the accepted range.");
        }
    }

    const type = cin.substring(12,15);

    if (cin.length >= 15 && !/^[A-Z]{3}$/.test(type)) {
        errors.push("Characters 13–15 must be a three-letter company classification.");
    } else if (cin.length >= 15 && !companyTypes[type]) {
        errors.push(`Unrecognised company classification: ${type}.`);
    }

    if (cin.length >= 21 && !/^\d{6}$/.test(cin.substring(15,21))) {
        errors.push("The final six characters must be a numeric registration number.");
    }

    if (errors.length) {
        return {valid:false,type:"CIN",value:cin,errors};
    }

    return {
        valid:true,
        type:"CIN",
        value:cin,
        listing:cin[0] === "L" ? "Listed" : "Unlisted",
        industry:cin.substring(1,6),
        state:stateCodes[state],
        stateCode:state,
        year:year,
        companyType:companyTypes[type],
        classification:type,
        registration:cin.substring(15,21)
    };
}

function validateLLPIN(value) {
    const llpin = value.replace(/\s/g,"").toUpperCase();
    const errors = [];

    if (!/^[A-Z]{3}-?\d{4}$/.test(llpin)) {
        errors.push("Expected three letters followed by four digits.");
        errors.push("A hyphen may appear only after the first three letters.");
        return {valid:false,type:"LLPIN",value:llpin,errors};
    }

    return {
        valid:true,
        type:"LLPIN",
        value:llpin,
        formatted:llpin.replace(/^([A-Z]{3})(\d{4})$/,"$1-$2")
    };
}

function addDetail(container,label,value) {
    const box = document.createElement("div");
    box.className = "result-detail";

    const name = document.createElement("span");
    name.className = "detail-label";
    name.textContent = label;

    const detail = document.createElement("strong");
    detail.className = "detail-value";
    detail.textContent = value;

    box.append(name,detail);
    container.appendChild(box);
}

function displayResult(data) {
    const card = document.createElement("article");
    card.className = "result-card " +
        (data.valid ? "valid-result" : "invalid-result");

    const header = document.createElement("div");
    header.className = "result-card-header";

    const heading = document.createElement("h3");
    heading.textContent =
        data.type === "CIN" ? "Company Identification Number" :
        data.type === "LLPIN" ? "LLP Identification Number" :
        "Unidentified Identifier";

    const badge = document.createElement("span");
    badge.className = "result-badge " +
        (data.valid ? "valid-badge" : "invalid-badge");
    badge.textContent = data.valid ? "Valid Format" : "Invalid Format";

    header.append(heading,badge);
    card.appendChild(header);

    const number = document.createElement("p");
    number.className = "result-number";
    number.textContent = data.value;
    card.appendChild(number);

    const details = document.createElement("div");
    details.className = "result-details";

    if (!data.valid) {
        addDetail(details,"Identifier type",
            data.type === "UNKNOWN" ? "Not identified" :
            data.type === "CIN" ? "Company" : "LLP");

        card.appendChild(details);

        const errorTitle = document.createElement("h4");
        errorTitle.className = "error-heading";
        errorTitle.textContent = "Exact validation errors";
        card.appendChild(errorTitle);

        const list = document.createElement("ul");
        list.className = "error-list";

        data.errors.forEach(error => {
            const item = document.createElement("li");
            item.textContent = error;
            list.appendChild(item);
        });

        card.appendChild(list);
        results.appendChild(card);
        return;
    }

    if (data.type === "CIN") {
        addDetail(details,"Entity type","Company");
        addDetail(details,"Listing status",data.listing);
        addDetail(details,"Industry code",data.industry);
        addDetail(details,"State",data.state);
        addDetail(details,"State code",data.stateCode);
        addDetail(details,"Year of incorporation",data.year);
        addDetail(details,"Company type",data.companyType);
        addDetail(details,"Classification code",data.classification);
        addDetail(details,"Registration number",data.registration);
        addDetail(details,"MCA verification","Not performed");
    }

    if (data.type === "LLPIN") {
        addDetail(details,"Entity type","Limited Liability Partnership");
        addDetail(details,"Formatted LLPIN",data.formatted);
        addDetail(details,"Format","Valid format");
        addDetail(details,"Listing status","Not applicable");
        addDetail(details,"State","Not encoded in LLPIN");
        addDetail(details,"Incorporation year","Not encoded in LLPIN");
        addDetail(details,"LLP name","Requires MCA lookup");
        addDetail(details,"Current LLP status","Requires MCA lookup");
        addDetail(details,"MCA verification","Not performed");
    }

    card.appendChild(details);

    const note = document.createElement("p");
    note.className = "verification-note";
    note.textContent =
        "Format validation only. This result does not confirm official registration, legal existence, active status or current listing status.";

    card.appendChild(note);
    results.appendChild(card);
}

function checkRegistrations() {
    inputError.textContent = "";
    results.innerHTML = "";

    const entries = input.value
        .split(/\n/)
        .map(item => item.trim().replace(/\s/g,""))
        .filter(Boolean);

    if (!entries.length) {
        inputError.textContent = "Please enter a CIN or LLPIN.";
        return;
    }

    if (entries.length > 100) {
        inputError.textContent = "Maximum 100 identifiers are allowed at a time.";
        return;
    }

    let valid = 0;
    let invalid = 0;

    entries.forEach(entry => {
        const type = identifyNumber(entry);

        let data;

        if (type === "CIN") {
            data = validateCIN(entry);
        } else if (type === "LLPIN") {
            data = validateLLPIN(entry);
        } else {
            data = {
                valid:false,
                type:"UNKNOWN",
                value:entry,
                errors:["Identifier could not be recognised as a CIN or LLPIN."]
            };
        }

        if (data.valid) valid++;
        else invalid++;

        displayResult(data);
    });

    document.getElementById("totalCount").textContent = entries.length;
    document.getElementById("validCount").textContent = valid;
    document.getElementById("invalidCount").textContent = invalid;

    document.getElementById("resultsContainer")
        .scrollIntoView({behavior:"smooth",block:"start"});
}

function clearAll() {
    input.value = "";
    inputError.textContent = "";

    results.innerHTML =
        '<div class="empty-results">Your results will appear here after checking.</div>';

    document.getElementById("totalCount").textContent = "0";
    document.getElementById("validCount").textContent = "0";
    document.getElementById("invalidCount").textContent = "0";
}

checkButton.addEventListener("click",checkRegistrations);
clearButton.addEventListener("click",clearAll);

</script>

</body>
</html>
```

## Test it after saving

Paste these two entries together\:



```text
U74140DL2020PTC123456
AAB-1234
```



You should see two separate result cards and the counters should show two valid formats.

**Please remember\:** the classification mapping and LLPIN structure in this starter implementation should be checked against current MCA specifications before you submit it as an authoritative validator. The current code is a front-end format checker, not a live MCA verification service.

## User

Can u change the whiteness in the website to make it dark

## Assistant

Yes\! Let's change Filesure into a **dark luxury pink and burgundy theme** instead of the current white-heavy design. We'll keep the pink accents, but make the backgrounds deep burgundy, charcoal and plum.

You only need to change the CSS. **No need to touch your JavaScript or HTML.**

### Replace the existing `<style> ... </style>` section in `index.html` with this\:



```css

:root {
    --pink: #ff4fa3;
    --dark-pink: #d63384;
    --burgundy: #190817;
    --background: #100812;
    --white: #211324;
    --text: #fce7f3;
    --muted: #c5a7ba;
    --border: #49233f;
    --green: #4ade80;
    --red: #fb7185;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: var(--background);
    color: var(--text);
    line-height: 1.6;
}

button, textarea {
    font: inherit;
}

.header {
    background: #190817;
    color: white;
    padding: 18px 7%;
    position: sticky;
    top: 0;
    z-index: 10;
    border-bottom: 1px solid #51213f;
}

.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: 1px;
}

.logo span {
    color: #ff4fa3;
}

.navigation {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.navigation a {
    text-decoration: none;
    color: #fce7f3;
    font-size: 14px;
}

.navigation a:hover {
    color: #ff4fa3;
}

.hero {
    background:
        radial-gradient(circle at 80% 20%, #69204d 0%, transparent 35%),
        linear-gradient(130deg, #160817, #3b1232, #72194e);
    color: white;
    padding: 90px 8%;
    display: grid;
    grid-template-columns: 1.4fr 0.8fr;
    align-items: center;
    gap: 40px;
}

.eyebrow {
    color: #ff70b5;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 2px;
    margin-bottom: 12px;
    display: block;
}

.hero .eyebrow {
    color: #ffc1df;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 58px);
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #ff78bb;
}

.hero p {
    color: #f5d5e7;
    max-width: 570px;
    margin-bottom: 25px;
}

.primary-button, .secondary-button {
    border: none;
    padding: 13px 23px;
    border-radius: 9px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.2s;
}

.primary-button {
    background: linear-gradient(120deg, #ff4fa3, #c02673);
    color: white;
    box-shadow: 0 5px 20px #d6338440;
}

.primary-button:hover {
    transform: translateY(-2px);
    filter: brightness(1.15);
}

.secondary-button {
    background: #382039;
    color: #ffd4e9;
    border: 1px solid #754263;
}

.secondary-button:hover {
    background: #522344;
}

.hero-card {
    background: rgba(25, 8, 23, 0.72);
    border: 1px solid #a34c7e;
    border-radius: 20px;
    padding: 30px;
    backdrop-filter: blur(10px);
    box-shadow: 0 15px 40px #00000040;
}

.hero-card h2 {
    font-size: 25px;
    margin-bottom: 15px;
}

.hero-icon {
    font-size: 48px;
    margin-bottom: 15px;
    color: #ff78bb;
}

section {
    padding: 65px 8%;
}

.section-heading {
    text-align: center;
    margin-bottom: 35px;
}

.section-heading h2 {
    color: #ffd4e9;
    font-size: clamp(27px, 4vw, 36px);
    margin-bottom: 10px;
}

.section-heading p {
    color: var(--muted);
}

.checker-section {
    background: #170d1b;
}

.checker-card {
    max-width: 850px;
    margin: auto;
    background: #251529;
    border: 1px solid #61304f;
    padding: 30px;
    border-radius: 18px;
    box-shadow: 0 15px 45px #00000050;
}

.input-header {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    flex-wrap: wrap;
    align-items: center;
    margin-bottom: 12px;
}

.input-header label {
    font-weight: bold;
    color: #ffe4f1;
}

.input-tag {
    color: #ff9dcc;
    background: #482039;
    border: 1px solid #743658;
    padding: 5px 10px;
    border-radius: 20px;
    font-size: 12px;
}

textarea {
    width: 100%;
    min-height: 155px;
    padding: 16px;
    resize: vertical;
    border: 1px solid #71415d;
    border-radius: 10px;
    outline: none;
    color: #ffe4f1;
    background: #140d18;
}

textarea::placeholder {
    color: #a98b9e;
}

textarea:focus {
    border-color: #ff4fa3;
    box-shadow: 0 0 0 3px #ec489920;
}

.input-hints {
    font-size: 12px;
    color: #c5a7ba;
    margin: 10px 0 15px;
}

.input-error {
    color: #fb7185;
    font-size: 13px;
    margin-bottom: 10px;
}

.action-buttons {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.results-section {
    background: #100812;
}

.summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
    max-width: 900px;
    margin: 0 auto 30px;
}

.summary-card {
    background: #251529;
    border: 1px solid #61304f;
    padding: 22px;
    border-radius: 13px;
    text-align: center;
}

.summary-card span {
    font-size: 13px;
    color: #c5a7ba;
}

.summary-card h3 {
    font-size: 30px;
    color: #ff70b5;
    margin-top: 5px;
}

#results {
    max-width: 950px;
    margin: auto;
}

.empty-results {
    padding: 35px;
    text-align: center;
    border: 1px dashed #70405e;
    border-radius: 14px;
    color: #c5a7ba;
    background: #1c1020;
}

.result-card {
    background: #251529;
    border: 1px solid #61304f;
    border-radius: 15px;
    padding: 23px;
    margin-bottom: 20px;
    box-shadow: 0 7px 22px #00000040;
}

.valid-result {
    border-left: 5px solid #4ade80;
}

.invalid-result {
    border-left: 5px solid #fb7185;
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
}

.result-card-header h3 {
    font-size: 17px;
    color: #ffe4f1;
}

.result-badge {
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.valid-badge {
    color: #86efac;
    background: #123b2b;
}

.invalid-badge {
    color: #fda4af;
    background: #4b1829;
}

.result-number {
    font-weight: bold;
    letter-spacing: 1px;
    overflow-wrap: anywhere;
    margin: 12px 0;
    color: #ff78bb;
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, minmax(0,1fr));
    gap: 12px;
    margin-top: 18px;
}

.result-detail {
    padding: 13px;
    border-radius: 9px;
    background: #180f1d;
    border: 1px solid #4a2941;
    min-width: 0;
}

.detail-label {
    display: block;
    color: #c5a7ba;
    font-size: 12px;
    margin-bottom: 5px;
}

.detail-value {
    display: block;
    overflow-wrap: anywhere;
    color: #ffe4f1;
    font-size: 14px;
}

.error-heading {
    margin-top: 18px;
    color: #fda4af;
}

.error-list {
    padding-left: 22px;
    margin-top: 10px;
    color: #fda4af;
    font-size: 14px;
}

.error-list li {
    margin-bottom: 7px;
}

.verification-note {
    margin-top: 18px;
    padding: 12px;
    border-radius: 8px;
    background: #35182e;
    border-left: 3px solid #ff4fa3;
    font-size: 12px;
    color: #f4c4dd;
}

.results-disclaimer {
    max-width: 950px;
    margin: 25px auto 0;
    font-size: 12px;
    color: #c5a7ba;
    text-align: center;
}

#about {
    background: #170d1b;
}

.steps-grid, .information-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.step-card, .information-card {
    background: #251529;
    border: 1px solid #61304f;
    padding: 25px;
    border-radius: 14px;
    transition: 0.25s;
}

.step-card:hover, .information-card:hover {
    transform: translateY(-4px);
    border-color: #d63384;
    box-shadow: 0 10px 30px #00000040;
}

.step-number {
    display: inline-grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: #4a1d3b;
    color: #ff8ac2;
    font-weight: bold;
    margin-bottom: 15px;
}

.step-card h3, .information-card h3 {
    color: #ffd4e9;
    margin-bottom: 10px;
}

.step-card p, .information-card p {
    color: #c5a7ba;
    font-size: 14px;
}

#faq {
    background: #100812;
}

.faq-list {
    max-width: 800px;
    margin: auto;
}

.faq-item {
    padding: 20px;
    background: #251529;
    border: 1px solid #61304f;
    border-radius: 10px;
    margin-bottom: 12px;
}

.faq-item h3 {
    font-size: 16px;
    color: #ffd4e9;
    margin-bottom: 7px;
}

.faq-item p {
    font-size: 14px;
    color: #c5a7ba;
}

.footer {
    background: #190817;
    color: white;
    padding: 35px 8%;
    text-align: center;
    border-top: 1px solid #51213f;
}

.footer p {
    color: #dcb2ca;
    font-size: 13px;
    margin-top: 8px;
}

@media(max-width: 750px) {
    .hero {
        grid-template-columns: 1fr;
        padding: 65px 7%;
    }

    .navigation {
        gap: 12px;
    }

    .summary-grid {
        grid-template-columns: 1fr;
    }

    .steps-grid, .information-grid {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 500px) {
    .header {
        padding: 15px 5%;
    }

    .navbar {
        align-items: flex-start;
        flex-direction: column;
    }

    section {
        padding: 48px 5%;
    }

    .checker-card {
        padding: 18px;
    }

    .result-details {
        grid-template-columns: 1fr;
    }

    .action-buttons button {
        width: 100%;
    }
}
```



(New theme) Your website will now have\:

- Deep burgundy and black backgrounds.
- Pink and magenta gradients.
- Dark input boxes and result cards.
- Bright pink headings and buttons.
- Green valid and red invalid indicators.
- Dark FAQ, information and footer sections.

**After replacing the CSS, save and refresh your page.** Your CIN/LLPIN checker functionality will remain unchanged.

## User

ITS STILL THE SAMEEEE

## Assistant

Okay 😭 Don't worry. We'll fix it.

If the website is **still completely white**, the new CSS probably isn't being applied, or another stylesheet is overriding it.

Let's check exactly where the problem is instead of changing random code.

**First, do this\:**

1. Open `index.html` in VS Code.
2. Press `Ctrl + F` \(or `Cmd + F` on Mac).
3. Search for `<style>`\.
4. Check whether the dark CSS is actually inside that section.
5. Save using `Ctrl + S`\.
6. Refresh your website.

**Now send me a screenshot of\:**

- Your `index.html` code showing the `<style>` section.
- Your website in the browser.

I'll identify what's wrong and give you the exact correction. We won't change the working CIN/LLPIN checker logic.

## User

UGH PLEASEEE GIVE ME THE ONE SINGLE CODE FOR STYLE.CSS

## Assistant

YES 😭 Here is the **complete single `style.css` code** for Filesure. This will give your website a dark burgundy, black and pink theme.

**Follow these steps\:**

1. Open `style.css` in VS Code.
2. Select everything inside it (`Ctrl + A`\).
3. Delete it.
4. Paste this entire code.
5. Save (`Ctrl + S`\).
6. Refresh your website.



```css

/* =====================================
   FILESURE - COMPLETE DARK THEME
===================================== */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #10080e;
    color: #f8eaf2;
    line-height: 1.6;
}

/* HEADER */

header {
    background: #210b19;
    padding: 18px 7%;
    border-bottom: 1px solid #542039;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

nav a {
    color: #f8d8e8;
    text-decoration: none;
    margin-left: 22px;
    font-weight: bold;
}

nav a:hover {
    color: #ff4f9a;
}

.logo {
    color: #ff4f9a;
    font-size: 27px;
    font-weight: bold;
}

/* HERO SECTION */

.hero {
    text-align: center;
    padding: 85px 20px;
    background: linear-gradient(135deg, #260d20, #10080e 70%);
}

.hero h1 {
    font-size: 48px;
    color: #ffffff;
    margin-bottom: 18px;
}

.hero h1 span {
    color: #ff4f9a;
}

.hero p {
    color: #d8bdcb;
    max-width: 700px;
    margin: 0 auto 25px;
    font-size: 17px;
}

/* GENERAL SECTIONS */

section {
    padding: 65px 7%;
}

section h2 {
    text-align: center;
    color: #ff6ba9;
    font-size: 30px;
    margin-bottom: 25px;
}

section p {
    color: #d8c2ce;
}

/* CHECKER SECTION */

.checker-section {
    background: #180d16;
}

.checker-box {
    max-width: 850px;
    margin: 25px auto;
    padding: 35px;
    background: #281522;
    border: 1px solid #71304f;
    border-radius: 18px;
    box-shadow: 0 10px 35px rgba(0, 0, 0, 0.35);
}

.checker-box h2 {
    color: #ff6ba9;
}

.checker-box label {
    display: block;
    color: #ffe0ed;
    margin-bottom: 12px;
    font-weight: bold;
}

/* TEXTAREA AND INPUTS */

textarea,
input,
select {
    width: 100%;
    padding: 15px;
    background: #120b12;
    color: #ffffff;
    border: 1px solid #87415f;
    border-radius: 10px;
    font-size: 15px;
    outline: none;
    margin-bottom: 15px;
}

textarea {
    min-height: 150px;
    resize: vertical;
}

textarea::placeholder,
input::placeholder {
    color: #a88b9b;
}

textarea:focus,
input:focus,
select:focus {
    border-color: #ff4f9a;
    box-shadow: 0 0 0 3px rgba(255, 79, 154, 0.15);
}

/* BUTTONS */

button {
    padding: 13px 25px;
    border: none;
    border-radius: 9px;
    background: linear-gradient(135deg, #ff4f9a, #a51d61);
    color: white;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    margin: 5px;
    transition: 0.3s;
}

button:hover {
    transform: translateY(-2px);
    background: linear-gradient(135deg, #ff80b7, #d52b7c);
    box-shadow: 0 5px 18px rgba(255, 79, 154, 0.25);
}

#clearButton {
    background: #49303f;
    border: 1px solid #80516a;
}

#clearButton:hover {
    background: #674258;
}

/* ERROR MESSAGE */

#error,
.input-error,
#inputError {
    color: #ff7777;
    margin-top: 10px;
}

/* COUNTERS */

.stats,
.statistics,
.counter-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 18px;
    margin: 30px auto;
}

.stat-card,
.counter-card {
    background: #291523;
    border: 1px solid #71304f;
    border-radius: 12px;
    padding: 20px;
    min-width: 140px;
    text-align: center;
}

.stat-card h3,
.counter-card h3 {
    color: #ff80b7;
    font-size: 25px;
}

/* RESULTS */

#results,
.results,
#resultsContainer {
    color: #f8eaf2;
}

.result-card {
    background: #281522;
    border: 1px solid #71304f;
    border-radius: 12px;
    padding: 22px;
    margin: 18px 0;
    overflow-wrap: anywhere;
}

.result-card h3 {
    color: #ff80b7;
    margin-bottom: 12px;
}

.result-card p {
    color: #e6d2dc;
    margin: 7px 0;
}

.valid,
.status-valid {
    color: #65e6a5;
    font-weight: bold;
}

.invalid,
.status-invalid {
    color: #ff7777;
    font-weight: bold;
}

/* INFORMATION CARDS */

.card-container,
.cards-container,
.info-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 22px;
    margin-top: 30px;
}

.card,
.info-card {
    background: #281522;
    border: 1px solid #653047;
    border-radius: 14px;
    padding: 25px;
    transition: 0.3s;
}

.card:hover,
.info-card:hover {
    transform: translateY(-5px);
    border-color: #ff4f9a;
}

.card h3,
.info-card h3 {
    color: #ff80b7;
    margin-bottom: 12px;
}

/* ABOUT SECTION */

#about,
.about-section {
    background: #10080e;
}

#about p,
.about-section p {
    max-width: 850px;
    margin: 12px auto;
    text-align: center;
}

/* HOW IT WORKS */

#how-it-works,
.how-it-works {
    background: #1b0e19;
}

/* FAQ */

.faq,
#faq {
    background: #10080e;
}

.faq-item {
    max-width: 850px;
    margin: 15px auto;
    padding: 20px;
    background: #281522;
    border: 1px solid #653047;
    border-radius: 10px;
}

.faq-item h3 {
    color: #ff80b7;
    margin-bottom: 8px;
}

/* LINKS */

a {
    color: #ff80b7;
}

a:hover {
    color: #ffffff;
}

/* FOOTER */

footer {
    background: #210b19;
    border-top: 1px solid #542039;
    padding: 30px 7%;
    text-align: center;
    color: #c9a9ba;
}

footer p {
    margin: 5px 0;
}

/* RESPONSIVE DESIGN */

@media (max-width: 768px) {

    header {
        padding: 15px 5%;
    }

    nav {
        flex-direction: column;
        text-align: center;
    }

    nav a {
        margin: 7px;
        display: inline-block;
    }

    .hero {
        padding: 55px 18px;
    }

    .hero h1 {
        font-size: 34px;
    }

    section {
        padding: 45px 5%;
    }

    .checker-box {
        padding: 22px;
    }

    section h2 {
        font-size: 25px;
    }

    button {
        width: 100%;
        margin: 6px 0;
    }

    .stats,
    .statistics,
    .counter-container {
        flex-direction: column;
    }
}
```



**VERY IMPORTANT\:** Your `index.html` must contain this line inside the `<head>` section\:



```html
<link rel="stylesheet" href="style.css">
```



Also, if your `index.html` still contains an old `<style>...</style>` block, remove that old block so it doesn't override this stylesheet.

Your `script.js` does not need to be changed.

## User

Can u pleaseeeee put it in the HTML code 😭😭

## Assistant

YESSS 😭❤️ We're doing everything in ONE FILE now. No more separate CSS confusion.

I'll put the HTML, dark burgundy/pink styling, and your existing CIN/LLPIN checker JavaScript together in a single `index.html`\.

**One thing\:** I don't have your exact latest HTML and JavaScript source in this message, so I don't want to accidentally remove or break your working checker.

Please paste your current `index.html` here (or upload it). I'll return **one complete replacement `index.html`** with\:

- (Dark theme) Black, deep burgundy and pink throughout.
- CIN and LLPIN checker working.
- Valid and invalid results.
- Company/LLP identification and decoded details.
- Counters and Clear All button.
- Responsive mobile design.
- No need for a separate `style.css` or `script.js`\.

You'll only have to copy, paste and save one file. 😭

## User

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Filesure helps check Indian Company Identification Numbers (CIN) and LLP Identification Numbers (LLPIN).">
<title>Filesure | CIN & LLPIN Checker</title>

<style>
:root {
    --pink: #ec4899;
    --dark-pink: #a21caf;
    --burgundy: #42102e;
    --background: #fff5fa;
    --white: #ffffff;
    --text: #321528;
    --muted: #80677a;
    --border: #f0c9dc;
    --green: #15803d;
    --red: #be123c;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: var(--background);
    color: var(--text);
    line-height: 1.6;
}

button, textarea {
    font: inherit;
}

.header {
    background: var(--burgundy);
    color: white;
    padding: 18px 7%;
    position: sticky;
    top: 0;
    z-index: 10;
}

.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: 1px;
}

.logo span {
    color: #f9a8d4;
}

.navigation {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.navigation a {
    text-decoration: none;
    color: white;
    font-size: 14px;
}

.navigation a:hover {
    color: #f9a8d4;
}

.hero {
    background: linear-gradient(130deg, #4a1034, #94145f, #e43d91);
    color: white;
    padding: 90px 8%;
    display: grid;
    grid-template-columns: 1.4fr 0.8fr;
    align-items: center;
    gap: 40px;
}

.eyebrow {
    color: #db2777;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 2px;
    margin-bottom: 12px;
    display: block;
}

.hero .eyebrow {
    color: #fbcfe8;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 58px);
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #f9a8d4;
}

.hero p {
    color: #fce7f3;
    max-width: 570px;
    margin-bottom: 25px;
}

.primary-button, .secondary-button {
    border: none;
    padding: 13px 23px;
    border-radius: 9px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.2s;
}

.primary-button {
    background: linear-gradient(120deg, #ec4899, #be185d);
    color: white;
}

.primary-button:hover {
    transform: translateY(-2px);
    filter: brightness(1.08);
}

.secondary-button {
    background: #fce7f3;
    color: var(--burgundy);
}

.secondary-button:hover {
    background: #fbcfe8;
}

.hero-card {
    background: rgba(255,255,255,0.12);
    border: 1px solid rgba(255,255,255,0.3);
    border-radius: 20px;
    padding: 30px;
    backdrop-filter: blur(10px);
}

.hero-card h2 {
    font-size: 25px;
    margin-bottom: 15px;
}

.hero-card p {
    margin: 0;
}

.hero-icon {
    font-size: 48px;
    margin-bottom: 15px;
}

section {
    padding: 65px 8%;
}

.section-heading {
    text-align: center;
    margin-bottom: 35px;
}

.section-heading h2 {
    color: var(--burgundy);
    font-size: clamp(27px, 4vw, 36px);
    margin-bottom: 10px;
}

.section-heading p {
    color: var(--muted);
}

.checker-section {
    background: #fff0f7;
}

.checker-card {
    max-width: 850px;
    margin: auto;
    background: white;
    border: 1px solid var(--border);
    padding: 30px;
    border-radius: 18px;
    box-shadow: 0 15px 45px rgba(116, 25, 76, 0.09);
}

.input-header {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    flex-wrap: wrap;
    align-items: center;
    margin-bottom: 12px;
}

.input-header label {
    font-weight: bold;
}

.input-tag {
    color: #a21caf;
    background: #fce7f3;
    padding: 5px 10px;
    border-radius: 20px;
    font-size: 12px;
}

textarea {
    width: 100%;
    min-height: 155px;
    padding: 16px;
    resize: vertical;
    border: 1px solid #e8b8d0;
    border-radius: 10px;
    outline: none;
    color: var(--text);
    background: #fffafd;
}

textarea:focus {
    border-color: var(--pink);
    box-shadow: 0 0 0 3px rgba(236,72,153,0.12);
}

.input-hints {
    font-size: 12px;
    color: var(--muted);
    margin: 10px 0 15px;
}

.input-error {
    color: var(--red);
    font-size: 13px;
    margin-bottom: 10px;
}

.action-buttons {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.results-section {
    background: #fff8fc;
}

.summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
    max-width: 900px;
    margin: 0 auto 30px;
}

.summary-card {
    background: white;
    border: 1px solid var(--border);
    padding: 22px;
    border-radius: 13px;
    text-align: center;
}

.summary-card span {
    font-size: 13px;
    color: var(--muted);
}

.summary-card h3 {
    font-size: 30px;
    color: var(--dark-pink);
    margin-top: 5px;
}

#results {
    max-width: 950px;
    margin: auto;
}

.empty-results {
    padding: 35px;
    text-align: center;
    border: 1px dashed #dba4c1;
    border-radius: 14px;
    color: var(--muted);
}

.result-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 23px;
    margin-bottom: 20px;
    box-shadow: 0 7px 22px rgba(116,25,76,0.05);
}

.valid-result {
    border-left: 5px solid var(--green);
}

.invalid-result {
    border-left: 5px solid var(--red);
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
}

.result-card-header h3 {
    font-size: 17px;
    color: var(--burgundy);
}

.result-badge {
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.valid-badge {
    color: var(--green);
    background: #dcfce7;
}

.invalid-badge {
    color: var(--red);
    background: #ffe4e6;
}

.result-number {
    font-weight: bold;
    letter-spacing: 1px;
    overflow-wrap: anywhere;
    margin: 12px 0;
    color: #a21caf;
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, minmax(0,1fr));
    gap: 12px;
    margin-top: 18px;
}

.result-detail {
    padding: 13px;
    border-radius: 9px;
    background: #fff5fa;
    border: 1px solid #f5dce9;
    min-width: 0;
}

.detail-label {
    display: block;
    color: var(--muted);
    font-size: 12px;
    margin-bottom: 5px;
}

.detail-value {
    display: block;
    overflow-wrap: anywhere;
    color: var(--burgundy);
    font-size: 14px;
}

.error-heading {
    margin-top: 18px;
    color: var(--red);
}

.error-list {
    padding-left: 22px;
    margin-top: 10px;
    color: var(--red);
    font-size: 14px;
}

.error-list li {
    margin-bottom: 7px;
}

.verification-note {
    margin-top: 18px;
    padding: 12px;
    border-radius: 8px;
    background: #fff0f5;
    border-left: 3px solid var(--pink);
    font-size: 12px;
    color: #75405b;
}

.results-disclaimer {
    max-width: 950px;
    margin: 25px auto 0;
    font-size: 12px;
    color: var(--muted);
    text-align: center;
}

.steps-grid, .information-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.step-card, .information-card {
    background: white;
    border: 1px solid var(--border);
    padding: 25px;
    border-radius: 14px;
}

.step-number {
    display: inline-grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: #fce7f3;
    color: #a21caf;
    font-weight: bold;
    margin-bottom: 15px;
}

.step-card h3, .information-card h3 {
    color: var(--burgundy);
    margin-bottom: 10px;
}

.step-card p, .information-card p {
    color: var(--muted);
    font-size: 14px;
}

.faq-list {
    max-width: 800px;
    margin: auto;
}

.faq-item {
    padding: 20px;
    background: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    margin-bottom: 12px;
}

.faq-item h3 {
    font-size: 16px;
    color: var(--burgundy);
    margin-bottom: 7px;
}

.faq-item p {
    font-size: 14px;
    color: var(--muted);
}

.footer {
    background: var(--burgundy);
    color: white;
    padding: 35px 8%;
    text-align: center;
}

.footer p {
    color: #fbcfe8;
    font-size: 13px;
    margin-top: 8px;
}

@media(max-width: 750px) {
    .hero {
        grid-template-columns: 1fr;
        padding: 65px 7%;
    }

    .navigation {
        gap: 12px;
        font-size: 12px;
    }

    .summary-grid {
        grid-template-columns: 1fr;
    }

    .steps-grid, .information-grid {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 500px) {
    .header {
        padding: 15px 5%;
    }

    .navbar {
        align-items: flex-start;
        flex-direction: column;
    }

    section {
        padding: 48px 5%;
    }

    .checker-card {
        padding: 18px;
    }

    .result-details {
        grid-template-columns: 1fr;
    }

    .action-buttons button {
        width: 100%;
    }
}
</style>
</head>

<body>

<header class="header">
    <nav class="navbar">
        <div class="logo">File<span>sure.</span></div>
        <div class="navigation">
            <a href="#home">Home</a>
            <a href="#checker">Checker</a>
            <a href="#about">About</a>
            <a href="#faq">FAQ</a>
        </div>
    </nav>
</header>

<main>

<section class="hero" id="home">
    <div>
        <span class="eyebrow">SMART BUSINESS IDENTIFICATION</span>
        <h1>Verify with <span>confidence.</span></h1>
        <p>
            A simple way to validate the format of Indian Company
            Identification Numbers and LLP Identification Numbers.
            Understand the details encoded in your identifier.
        </p>
        <a href="#checker">
            <button class="primary-button" type="button">Start Checking</button>
        </a>
    </div>

    <div class="hero-card">
        <div class="hero-icon">✦</div>
        <h2>Filesure Checker</h2>
        <p>
            Check CIN and LLPIN formats, identify errors and
            decode available company information in seconds.
        </p>
    </div>
</section>

<section class="checker-section" id="checker">
    <div class="section-heading">
        <span class="eyebrow">IDENTIFIER VALIDATION</span>
        <h2>Check Your CIN or LLPIN</h2>
        <p>Enter one or more identifiers, one per line.</p>
    </div>

    <div class="checker-card">
        <div class="input-header">
            <label for="registrationInput">Enter CIN or LLPIN</label>
            <span class="input-tag">Multiple entries supported</span>
        </div>

        <textarea id="registrationInput"
            placeholder="Enter CIN or LLPIN here&#10;Example: U74140DL2020PTC123456&#10;AAB-1234"></textarea>

        <div class="input-hints">
            Enter each identifier on a separate line.
        </div>

        <p id="inputError" class="input-error" role="alert"></p>

        <div class="action-buttons">
            <button id="checkButton" class="primary-button" type="button">
                Check Identifiers
            </button>
            <button id="clearButton" class="secondary-button" type="button">
                Clear All
            </button>
        </div>
    </div>
</section>

<section class="results-section" id="resultsContainer">
    <div class="section-heading">
        <span class="eyebrow">YOUR REPORT</span>
        <h2>Verification Results</h2>
        <p>Detailed results for each entered identifier.</p>
    </div>

    <div class="summary-grid">
        <div class="summary-card">
            <span>Total Entries</span>
            <h3 id="totalCount">0</h3>
        </div>
        <div class="summary-card">
            <span>Valid Formats</span>
            <h3 id="validCount">0</h3>
        </div>
        <div class="summary-card">
            <span>Invalid Formats</span>
            <h3 id="invalidCount">0</h3>
        </div>
    </div>

    <div id="results">
        <div class="empty-results">
            Your results will appear here after checking.
        </div>
    </div>

    <p class="results-disclaimer">
        Filesure performs structural format validation and CIN decoding.
        It does not independently confirm MCA registration, company existence,
        active status or current stock-exchange listing.
    </p>
</section>

<section id="about">
    <div class="section-heading">
        <span class="eyebrow">HOW IT WORKS</span>
        <h2>Simple. Clear. Informative.</h2>
        <p>Understand how Filesure processes your identifiers.</p>
    </div>

    <div class="steps-grid">
        <div class="step-card">
            <span class="step-number">01</span>
            <h3>Enter Identifier</h3>
            <p>Paste your CIN or LLPIN in the checker.</p>
        </div>

        <div class="step-card">
            <span class="step-number">02</span>
            <h3>Validate Format</h3>
            <p>The checker examines the identifier structure and its characters.</p>
        </div>

        <div class="step-card">
            <span class="step-number">03</span>
            <h3>View Results</h3>
            <p>See decoded CIN details or exact format errors.</p>
        </div>
    </div>
</section>

<section>
    <div class="section-heading">
        <span class="eyebrow">KNOW THE DIFFERENCE</span>
        <h2>CIN vs LLPIN</h2>
    </div>

    <div class="information-grid">
        <div class="information-card">
            <h3>Company CIN</h3>
            <p>
                A 21-character Corporate Identity Number. Its structure
                encodes listing character, industry code, state,
                incorporation year, company classification and
                registration number.
            </p>
        </div>

        <div class="information-card">
            <h3>LLP Identification Number</h3>
            <p>
                An identifier assigned to a Limited Liability Partnership.
                State, incorporation year and LLP status are not decoded
                from its characters by this checker.
            </p>
        </div>

        <div class="information-card">
            <h3>Official Verification</h3>
            <p>
                A format-valid identifier does not prove registration,
                legal existence or active status. Confirm these details
                through official MCA records.
            </p>
        </div>
    </div>
</section>

<section id="faq">
    <div class="section-heading">
        <span class="eyebrow">NEED TO KNOW</span>
        <h2>Frequently Asked Questions</h2>
    </div>

    <div class="faq-list">
        <div class="faq-item">
            <h3>What is a CIN?</h3>
            <p>
                CIN stands for Corporate Identity Number. It is a
                unique identifier assigned to companies registered
                under the Ministry of Corporate Affairs.
            </p>
        </div>

        <div class="faq-item">
            <h3>What is an LLPIN?</h3>
            <p>
                LLPIN stands for Limited Liability Partnership
                Identification Number.
            </p>
        </div>

        <div class="faq-item">
            <h3>Does a valid format mean the company is genuine?</h3>
            <p>
                No. Format validation only checks the identifier's
                structure. Official records must be checked to
                establish the entity's registration and current status.
            </p>
        </div>

        <div class="faq-item">
            <h3>Can I check multiple identifiers?</h3>
            <p>
                Yes. Enter each CIN or LLPIN on a separate line.
                Filesure processes up to 100 entries at once.
            </p>
        </div>
    </div>
</section>

</main>

<footer class="footer">
    <div class="logo">File<span>sure.</span></div>
    <p>Verify with confidence.</p>
    <p>©️ 2026 Filesure. Identifier format checker.</p>
</footer>


<script>

/* ==========================================
   FILESURE VALIDATION ENGINE
========================================== */

const stateCodes = {
    AN:"Andaman and Nicobar Islands",
    AP:"Andhra Pradesh",
    AR:"Arunachal Pradesh",
    AS:"Assam",
    BR:"Bihar",
    CH:"Chandigarh",
    CG:"Chhattisgarh",
    DD:"Dadra and Nagar Haveli and Daman and Diu",
    DL:"Delhi",
    GA:"Goa",
    GJ:"Gujarat",
    HR:"Haryana",
    HP:"Himachal Pradesh",
    JK:"Jammu and Kashmir",
    JH:"Jharkhand",
    KA:"Karnataka",
    KL:"Kerala",
    LA:"Ladakh",
    LD:"Lakshadweep",
    MP:"Madhya Pradesh",
    MH:"Maharashtra",
    MN:"Manipur",
    ML:"Meghalaya",
    MZ:"Mizoram",
    NL:"Nagaland",
    OD:"Odisha",
    OR:"Odisha (legacy code)",
    PB:"Punjab",
    PY:"Puducherry",
    RJ:"Rajasthan",
    SK:"Sikkim",
    TN:"Tamil Nadu",
    TS:"Telangana",
    TR:"Tripura",
    UP:"Uttar Pradesh",
    UK:"Uttarakhand",
    WB:"West Bengal"
};

const companyTypes = {
    PLC:"Public Limited Company",
    PTC:"Private Limited Company",
    OPC:"One Person Company",
    GOI:"Union Government Company",
    SGC:"State Government Company",
    FLC:"Public Limited Foreign Company",
    FTC:"Private Limited Foreign Company",
    NPL:"Section 8 / Non-Profit Company",
    ULL:"Unlimited Liability Public Company",
    ULT:"Unlimited Liability Private Company",
    GAP:"Guarantee and Association Public Company",
    GAT:"Guarantee and Association Private Company"
};

const input = document.getElementById("registrationInput");
const checkButton = document.getElementById("checkButton");
const clearButton = document.getElementById("clearButton");
const inputError = document.getElementById("inputError");
const results = document.getElementById("results");

function identifyNumber(value) {
    const clean = value.replace(/\s/g,"").toUpperCase();

    if (/^[LU][A-Z0-9]{20}$/.test(clean)) return "CIN";

    if (/^[A-Z]{3}-?\d{4}$/.test(clean)) return "LLPIN";

    if (/^[LU]/.test(clean) || clean.length === 21) return "CIN";

    if (/^[A-Z]{1,3}-?\d/.test(clean) || /^[A-Z]{3}/.test(clean)) {
        return "LLPIN";
    }

    return "UNKNOWN";
}

function validateCIN(value) {
    const cin = value.replace(/\s/g,"").toUpperCase();
    const errors = [];

    if (cin.length !== 21) {
        errors.push(`CIN must contain exactly 21 characters. You entered ${cin.length}.`);
    }

    if (!/^[LU]/.test(cin)) {
        errors.push("The first character must be L (Listed) or U (Unlisted).");
    }

    if (cin.length >= 6 && !/^\d{5}$/.test(cin.substring(1,6))) {
        errors.push("Characters 2–6 must be a five-digit industry code.");
    }

    const state = cin.substring(6,8);

    if (cin.length >= 8 && !stateCodes[state]) {
        errors.push(`Invalid state code: ${state}.`);
    }

    const year = cin.substring(8,12);

    if (cin.length >= 12) {
        if (!/^\d{4}$/.test(year)) {
            errors.push("Characters 9–12 must be a four-digit incorporation year.");
        } else if (Number(year) < 1857 || Number(year) > new Date().getFullYear()) {
            errors.push("The incorporation year is outside the accepted range.");
        }
    }

    const type = cin.substring(12,15);

    if (cin.length >= 15 && !/^[A-Z]{3}$/.test(type)) {
        errors.push("Characters 13–15 must be a three-letter company classification.");
    } else if (cin.length >= 15 && !companyTypes[type]) {
        errors.push(`Unrecognised company classification: ${type}.`);
    }

    if (cin.length >= 21 && !/^\d{6}$/.test(cin.substring(15,21))) {
        errors.push("The final six characters must be a numeric registration number.");
    }

    if (errors.length) {
        return {valid:false,type:"CIN",value:cin,errors};
    }

    return {
        valid:true,
        type:"CIN",
        value:cin,
        listing:cin[0] === "L" ? "Listed" : "Unlisted",
        industry:cin.substring(1,6),
        state:stateCodes[state],
        stateCode:state,
        year:year,
        companyType:companyTypes[type],
        classification:type,
        registration:cin.substring(15,21)
    };
}

function validateLLPIN(value) {
    const llpin = value.replace(/\s/g,"").toUpperCase();
    const errors = [];

    if (!/^[A-Z]{3}-?\d{4}$/.test(llpin)) {
        errors.push("Expected three letters followed by four digits.");
        errors.push("A hyphen may appear only after the first three letters.");
        return {valid:false,type:"LLPIN",value:llpin,errors};
    }

    return {
        valid:true,
        type:"LLPIN",
        value:llpin,
        formatted:llpin.replace(/^([A-Z]{3})(\d{4})$/,"$1-$2")
    };
}

function addDetail(container,label,value) {
    const box = document.createElement("div");
    box.className = "result-detail";

    const name = document.createElement("span");
    name.className = "detail-label";
    name.textContent = label;

    const detail = document.createElement("strong");
    detail.className = "detail-value";
    detail.textContent = value;

    box.append(name,detail);
    container.appendChild(box);
}

function displayResult(data) {
    const card = document.createElement("article");
    card.className = "result-card " +
        (data.valid ? "valid-result" : "invalid-result");

    const header = document.createElement("div");
    header.className = "result-card-header";

    const heading = document.createElement("h3");
    heading.textContent =
        data.type === "CIN" ? "Company Identification Number" :
        data.type === "LLPIN" ? "LLP Identification Number" :
        "Unidentified Identifier";

    const badge = document.createElement("span");
    badge.className = "result-badge " +
        (data.valid ? "valid-badge" : "invalid-badge");
    badge.textContent = data.valid ? "Valid Format" : "Invalid Format";

    header.append(heading,badge);
    card.appendChild(header);

    const number = document.createElement("p");
    number.className = "result-number";
    number.textContent = data.value;
    card.appendChild(number);

    const details = document.createElement("div");
    details.className = "result-details";

    if (!data.valid) {
        addDetail(details,"Identifier type",
            data.type === "UNKNOWN" ? "Not identified" :
            data.type === "CIN" ? "Company" : "LLP");

        card.appendChild(details);

        const errorTitle = document.createElement("h4");
        errorTitle.className = "error-heading";
        errorTitle.textContent = "Exact validation errors";
        card.appendChild(errorTitle);

        const list = document.createElement("ul");
        list.className = "error-list";

        data.errors.forEach(error => {
            const item = document.createElement("li");
            item.textContent = error;
            list.appendChild(item);
        });

        card.appendChild(list);
        results.appendChild(card);
        return;
    }

    if (data.type === "CIN") {
        addDetail(details,"Entity type","Company");
        addDetail(details,"Listing status",data.listing);
        addDetail(details,"Industry code",data.industry);
        addDetail(details,"State",data.state);
        addDetail(details,"State code",data.stateCode);
        addDetail(details,"Year of incorporation",data.year);
        addDetail(details,"Company type",data.companyType);
        addDetail(details,"Classification code",data.classification);
        addDetail(details,"Registration number",data.registration);
        addDetail(details,"MCA verification","Not performed");
    }

    if (data.type === "LLPIN") {
        addDetail(details,"Entity type","Limited Liability Partnership");
        addDetail(details,"Formatted LLPIN",data.formatted);
        addDetail(details,"Format","Valid format");
        addDetail(details,"Listing status","Not applicable");
        addDetail(details,"State","Not encoded in LLPIN");
        addDetail(details,"Incorporation year","Not encoded in LLPIN");
        addDetail(details,"LLP name","Requires MCA lookup");
        addDetail(details,"Current LLP status","Requires MCA lookup");
        addDetail(details,"MCA verification","Not performed");
    }

    card.appendChild(details);

    const note = document.createElement("p");
    note.className = "verification-note";
    note.textContent =
        "Format validation only. This result does not confirm official registration, legal existence, active status or current listing status.";

    card.appendChild(note);
    results.appendChild(card);
}

function checkRegistrations() {
    inputError.textContent = "";
    results.innerHTML = "";

    const entries = input.value
        .split(/\n/)
        .map(item => item.trim().replace(/\s/g,""))
        .filter(Boolean);

    if (!entries.length) {
        inputError.textContent = "Please enter a CIN or LLPIN.";
        return;
    }

    if (entries.length > 100) {
        inputError.textContent = "Maximum 100 identifiers are allowed at a time.";
        return;
    }

    let valid = 0;
    let invalid = 0;

    entries.forEach(entry => {
        const type = identifyNumber(entry);

        let data;

        if (type === "CIN") {
            data = validateCIN(entry);
        } else if (type === "LLPIN") {
            data = validateLLPIN(entry);
        } else {
            data = {
                valid:false,
                type:"UNKNOWN",
                value:entry,
                errors:["Identifier could not be recognised as a CIN or LLPIN."]
            };
        }

        if (data.valid) valid++;
        else invalid++;

        displayResult(data);
    });

    document.getElementById("totalCount").textContent = entries.length;
    document.getElementById("validCount").textContent = valid;
    document.getElementById("invalidCount").textContent = invalid;

    document.getElementById("resultsContainer")
        .scrollIntoView({behavior:"smooth",block:"start"});
}

function clearAll() {
    input.value = "";
    inputError.textContent = "";

    results.innerHTML =
        '<div class="empty-results">Your results will appear here after checking.</div>';

    document.getElementById("totalCount").textContent = "0";
    document.getElementById("validCount").textContent = "0";
    document.getElementById("invalidCount").textContent = "0";
}

checkButton.addEventListener("click",checkRegistrations);
clearButton.addEventListener("click",clearAll);

</script>
</body>
</html>

## Assistant

FINALLYYYY 😭❤️ I have your actual code now. I've kept your Filesure layout and checker functionality, but changed the entire visual theme to **dark black, deep burgundy and rich pink**\.

This is your complete replacement HTML. You will not need separate CSS or JavaScript files.

### What to do

1. Open `index.html` in VS Code.
2. Press `Ctrl + A`\.
3. Delete everything.
4. Paste the complete code below.
5. Save with `Ctrl + S`\.
6. Refresh your website.

Log in to view this content.

**Important\:** This preserves your existing validation logic, including its current classification and LLPIN format assumptions. The dark theme changes the appearance, not the underlying validation rules.

After saving, open the updated `index.html` and refresh the page. Your website should now have a consistently dark appearance, including the input area, results, cards, FAQ and footer. 💗

## User

Okay it’s done

## Assistant

YAYYY 😭💗 Finally, Filesure has its dark burgundy and pink look\!

Now check these three things\:

1. Does the website look dark on both desktop and mobile?
2. Does the CIN checker still work?
3. Does **Clear All** reset everything correctly?

Next, we can work on making the CIN/LLPIN validation more accurate against MCA standards.

## User

Give a invalid CIN and LLPIN

## Assistant

You can use these deliberately incorrect examples to test Filesure\:

1\. **Invalid CIN\:** `X74140DL2020PTC123456`

- Invalid because the first character `X` is not a valid listed/unlisted indicator (`L` or `U`\).

2\. **Invalid LLPIN\:** `ABC-12345`

- Invalid because it contains five digits instead of the expected four in the format your current checker uses.

## User

Works

## Assistant

Great\! 🎉 Your Filesure checker is successfully identifying these invalid formats.

Next, test it with a **valid-format CIN and LLPIN** to make sure it recognises both correctly. Remember, format-valid does not necessarily mean officially registered with the MCA.

---

If you want, I can:

- Add input validation feedback
- Explain CIN decoding logic
- Describe interaction flow
