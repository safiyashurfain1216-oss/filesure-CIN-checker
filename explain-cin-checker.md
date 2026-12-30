# Explain CIN Checker

Source: https://chatgpt.com/share/6b34d181-3d78-83e8-be78-e949fefd1042

## User

Okay, this is my assignment that I got to complete in a day, but I don’t know what is the CINI have only general information that it is a company checking website where enter SAINNGST and you check out if it’s a valid company or not, it’s listed or like authentic or not. This is the only thing I know, but they want me to build it so I have no clue what to do, and I don’t know what are the structures that should come in this. The main features that are told in is to check it’s valid or not, and if not, what exactly is wrong companies LLP listed or under state year of corporation Company type? I don’t know how to get all these data, but I want you to help me.

## Assistant

First, don't panic. ❤️ This assignment looks complicated because it uses corporate and legal terminology, but the actual project is manageable, even if you are a beginner in web development.

I've gone through both screenshots. I want to explain the assignment from the very beginning, because I don't want you to start coding without understanding what you're building.

# 1\. What exactly is a CIN checker?

A **CIN Checker** is a website that helps someone identify and verify an Indian registered company using its Corporate Identity Number (CIN).

Think of it like this\:

- A person has a company registration number.
- They enter that number into your website.
- Your website checks whether the number follows the correct format.
- It identifies information encoded in the number.
- It displays the company's registration details, wherever authoritative data is available.

For example, imagine someone enters\:

`L17110MH1973PLC019786`

Your website should try to tell them\:

| Information | Meaning |
|--------|--------|
| CIN | L17110MH1973PLC019786 |
| Validity | Valid format |
| Entity type | Company |
| Listing status | Listed |
| State | Maharashtra |
| Incorporation year | 1973 |
| Company category | Public company |

This is an illustrative interpretation of the example, not a live verification of the company.

**Important\:** A number having a valid format does not automatically mean that the company is currently registered, active or genuine. Your website should distinguish between format validation and actual MCA record verification.

# 2\. First understand the two registration numbers

Your assignment asks you to support two different identifiers.

(Type 1)

**CIN – Corporate Identity Number**

Used for companies registered in India.

# 21 characters

Example: `L17110MH1973PLC019786`

---

(Type 2)

**LLPIN – Limited Liability Partnership Identification Number**

Used for LLPs registered in India.

# 7 characters

Example: `AAA-1234`

They are not interchangeable. Your website needs to recognise both.

# 3\. How does the website know all these details?

This is the most important part of your assignment.

A CIN is not just a random number. It contains information inside it.

Look at this breakdown\:

**Example CIN**

# L17110MH1973PLC019786

# L

Listed

# 17110

Industry code

# MH

Maharashtra

# 1973

Year

# PLC

Public company

# 019786

ROC number

The CIN is divided into six sections. This structure is documented by the Ministry of Corporate Affairs.

Your JavaScript can automatically separate these sections.

For example\:

- Character 1 tells you listed or unlisted.
- Characters 2–6 give the industry code.
- Characters 7–8 give the state code.
- Characters 9–12 give the year.
- Characters 13–15 give the company type.
- Characters 16–21 give the registration number.

This is called **CIN decoding**\.

You don't need to manually type all these details for every possible CIN. You can write JavaScript to extract them.

# 4\. But where do you get the actual company information?

There are two different ways.

**Method A: Decode the CIN**

Your website reads the information already contained in the number.

This can tell you\:

- Listed/unlisted indicator.
- State code.
- Incorporation year.
- Company type.
- Industry code.

**Method B: Verify against official company records**

This is where the actual company database comes in.

Your primary source should be the Indian government's Ministry of Corporate Affairs (MCA).



**Ministry of Corporate Affairs (MCA)**

The MCA maintains company and LLP master data.

You can search for a company using its CIN or an LLP using its LLPIN.







The MCA records are where you should look for information such as\:

- Actual company name.
- Current registration status.
- Date of incorporation.
- Registered state.
- Company category.
- Other available master data.

**One important limitation\:** The assignment doesn't provide you with an MCA API or a company database. The MCA's public search interface is not automatically a freely accessible API for your JavaScript. Don't assume you can fetch all live company records directly from it.

For a one-day assignment, I recommend building the decoder and validator first, and then adding an actual verification layer if a suitable official data source is available.

## 5\. What happens when someone enters an LLPIN?

This is a very important difference.

Unlike a CIN, an LLPIN does not encode the state, incorporation year, listing status or company type.

For example\:

`AAA-1234`

Your website can check whether it follows the expected format, but it cannot decode the LLP's details from those characters.

It must look up the LLPIN in a company/LLP database.

| Feature | CIN | LLPIN |
|--------|--------|--------|
| Identifies | Company | LLP |
| Format | 21 characters | 3 letters + hyphen + 4 digits |
| State | Encoded | Must look up |
| Year | Encoded | Must look up |
| Listing | Encoded | Not applicable |
| Company type | Encoded | LLP |

Sources: 

# 6\. What exactly should your website contain?

Now let's translate the company's requirements into actual website features.

I would build the website with the following structure.

**CIN &amp; LLPIN CHECKER** (Proposed design)

# Verify Indian businesses.

Check, decode and understand company registration identifiers.

**Enter your registration numbers**

One CIN or LLPIN per line. You can check multiple numbers together.

L17110MH1973PLC019786

AAA-1234

Enter another number...

Example input (Multiple entries)

**Check registration numbers →**

**Results dashboard**

# 01

Valid formats

# 01

Invalid formats

**CIN result** (Valid format)

L17110MH1973PLC019786

---

Entity **Company**

Listing indicator **Listed**

State **Maharashtra**

Year **1973**

Company type **Public**

Illustrative decoded information, not an actual MCA verification result.

That's the general direction I'd recommend for your interface.

### The features you need to implement

| Feature | What it does |
|--------|--------|
| Input box | Accepts multiple CINs and LLPINs |
| Auto detection | Identifies whether input is a CIN or LLPIN |
| Format validation | Checks length, characters and structure |
| Error detection | Explains exactly what is wrong |
| CIN decoder | Extracts the six CIN components |
| LLPIN checker | Validates LLPIN format |
| Company/LLP classification | Identifies the entity type |
| Database lookup | Retrieves actual company records if available |
| Results dashboard | Displays the information neatly |
| Clear/reset | Clears the input and results |

### 7\. What errors should your website identify?

The assignment specifically says that the website should explain what is wrong when an input is invalid.

For example\:

| User input | Expected response |
|--------|--------|
| Empty input | Please enter a CIN or LLPIN. |
| `ABC123` | Invalid length and format. |
| `L17110MH1973PLC` | CIN is incomplete. Expected 21 characters. |
| `X17110MH1973PLC019786` | Invalid listing indicator. |
| `AAA-12AB` | LLPIN must end in four digits. |
| `123456789` | Not a recognised CIN or LLPIN format. |

You should also check for\:

- Invalid state codes.
- Invalid year values.
- Unsupported company type codes.
- Extra spaces and special characters.

A particularly important distinction\:

(Valid format) **The number follows the expected structure.**

(Invalid format) **The number does not follow the expected structure.**

(Not found) **The number has a valid structure but no matching record was found in the connected database.**

(Inactive) **An official record identifies the entity as inactive.**

Don't label a company fake simply because its CIN format is incorrect or because your database cannot find it.

# 8\. Where will you get the data?

Here is what I would do.

There are three possible approaches\:

**Option 1: MCA website**

Use the official MCA search to manually verify sample CINs and LLPINs.



**Option 2: MCA Corporate Data Management Portal**

Explore its Company Master Details and LLP Master Details sections. It also provides metadata and data access information.



This is worth investigating because you may be able to obtain structured datasets for your project.

**Option 3: Create a small demonstration database**

If you cannot obtain an accessible official dataset or API within your deadline, create a small JSON dataset containing clearly labelled sample records.

For example\:



```javascript
const companies = [
  {
    cin: "U74900DL2015PTC282029",
    name: "Sample Technologies Private Limited",
    state: "Delhi",
    year: "2015",
    type: "Private Limited",
    status: "Demo record"
  }
];
```



This is only an illustrative record, not a verified company.

Your application can search this dataset and show matching records. For other valid-format numbers, it should say that no record is available in the demonstration database.

**My recommendation\:** Build a working CIN decoder, LLPIN validator, multi-input checker and results dashboard. Add MCA-backed verification if you can access a suitable source. Never present invented company information as official data.

# 9\. What technology should you use?

Since you have already worked with HTML, CSS and JavaScript for your internship website, I recommend using those technologies.

You don't need to learn React, Python or PHP from scratch for this assignment.

| Technology | Purpose |
|--------|--------|
| HTML | Website structure |
| CSS | Styling and responsive design |
| JavaScript | Validation, decoding and search |
| JSON | Storing demonstration company records |
| GitHub | Publishing your code |
| Netlify / Vercel | Hosting your website |

### How the system will work

**User enters CIN / LLPIN**

**JavaScript identifies the number type**

**Validates the number**

**Valid**

Decode / database lookup

**Invalid**

Show exact error

**Display results dashboard**

# 10\. How to complete this in one day

I would divide your work into five stages.

1. **Hour 1 – Understand the format**
   
   Learn CIN structure, LLPIN structure, state codes and company types.
2. **Hours 2–3 – Build the interface**
   
   Create the homepage, input area, check button and results section.
3. **Hours 4–5 – Write JavaScript**
   
   Implement CIN validation, LLPIN validation, decoding, bulk checking and error messages.
4. **Hour 6 – Database and testing**
   
   Add sample records, test valid and invalid numbers, and test long inputs.
5. **Hour 7 – Hosting and submission**
   
   Publish on Netlify, push everything to GitHub and record your demonstration video.

An aggressive one-day schedule. Allow extra time for troubleshooting and data access.

# 11\. What will Filesure evaluate?

Your screenshot gives the exact marking scheme.

**Project evaluation – 100 points**

Notice something very important: **AI steering carries 35 points\!**

They want to see how you used AI to build the project, not just the final website.

You must submit\:

1. Live website link – accessible without signing in.
2. Public GitHub repository – with your code.
3. Full AI conversations – unedited, shared through chat links AND saved as Markdown (`.md`\) files in a folder named `ai-chats` in your repository.
4. A 5-minute project demonstration video (10 minutes maximum).

Do not recreate or rewrite your AI conversations. Export your actual conversations, including your own messages, as instructed.

# 12\. Let's start building your actual project

I suggest we build this as a professional corporate verification platform, not a basic college assignment.

My proposed design direction\:



**Clean dashboard**

Professional layout and clear information hierarchy.



**Corporate identity**

Trustworthy colours, elegant cards and typography.

Before I start writing the code, I need just one decision\:

**Do you want me to build the complete project using HTML, CSS and JavaScript only, with a demonstration database initially and the possibility of connecting official MCA data later?**

That's the approach I'd recommend for your one-day deadline. We can build it step by step, with complete working code, and I'll explain every part in beginner-friendly language.

## User

Okay let’s start I’ll be using VS code only 
I WANT YOU TO REMEMBER EVERYTHING AND do not forget anything 
And help me step by step in it to build a clear and clean website

## Assistant

Let's do this\! ❤️ We'll build this together from an empty folder to a fully working, publicly hosted website.

I'll guide you like a beginner. I won't assume you know something, skip steps, or suddenly give you complicated code without explaining where it goes.

I've saved the important project requirements and our working preferences so we can maintain continuity.

# Our project: Filesure CIN &amp; LLPIN Checker

# FILESURE

(Project in progress)

**Corporate Identity Verification Platform**

A clean, professional website that helps users validate and understand Indian company and LLP registration numbers.

---

**Our technology**

(HTML) (CSS) (JavaScript) (JSON) (VS Code)

**Our approach**

- Separate HTML, CSS and JavaScript files.
- Responsive desktop and mobile design.
- Working CIN and LLPIN validation.
- Multiple-number checking.
- Clear error messages.
- CIN decoding and demonstration records.
- Honest distinction between format validation and official verification.
- Public deployment and GitHub repository.

## Step 1 – Create your project folder

(START HERE)

First, open **Visual Studio Code** on your laptop.



Follow these instructions\:

1. Open VS Code.
2. Click **File** in the top menu.
3. Select **Open Folder**\.
4. Create a new folder on your Desktop.
5. Name the folder\:

`FILESURE-CIN-CHECKER`

6\. Select that folder and click Open.

## Step 2 – Create these three files

Inside your newly created folder, create exactly these files\:

**FILESURE-CIN-CHECKER**

**index.html**

(HTML)

**style.css**

(CSS)

**script.js**

(JavaScript)

To create each file\:

- Right-click the folder name in the VS Code Explorer.
- Click **New File**\.
- Type the filename.
- Press Enter.

Do not put all the code into one file. We'll keep everything organised.

## Step 3 – Our development roadmap

This is the order we'll follow\:

**Project progress**

## %

## Your first task

For now, don't write any code.

**Just complete Steps 1 and 2.**

Then send me a screenshot of your VS Code showing the folder and three files.

I'll give you the complete first HTML code, tell you exactly where to paste it, and explain what each section does.

One thing I want us to remember throughout: we're not just trying to make a website that looks pretty. We're building something that works correctly, looks trustworthy, and meets every requirement Filesure has given you.

**Let's build it properly, one step at a time.** 🌷

## User

Give me the HTML code first with whatever they are asking for with proper information which they have asked for

## Assistant

Log in to view this content.Absolutely. We'll start with **`index.html`**\.

This first file will establish the complete structure of your Filesure website. I've included the features mentioned in the assignment, rather than making just a basic input page.

Our design will be a professional corporate verification platform with a white background, purple branding, clean typography and a dashboard-style results area.

## Step 1: Open `index.html` in VS Code

Select everything inside the file, delete it, and paste the following complete code.

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="Filesure helps users validate and decode Indian Corporate Identity Numbers (CIN) and Limited Liability Partnership Identification Numbers (LLPIN).">

    <meta name="keywords" content="CIN checker, LLPIN checker, company verification India, corporate identity number, company registration">

    <meta name="author" content="Filesure">

    <title>Filesure | CIN & LLPIN Checker</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- CSS File -->
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- HEADER / NAVIGATION -->

    <header class="header">

        <div class="container navbar">

            <a href="#" class="logo">
                <span class="logo-icon">F</span>
                <span>FILESURE</span>
            </a>

            <nav class="navigation">
                <a href="#home">Home</a>
                <a href="#checker">CIN Checker</a>
                <a href="#how-it-works">How It Works</a>
                <a href="#about">About</a>
            </nav>

            <a href="#checker" class="nav-button">
                Check Now
            </a>

        </div>

    </header>

    <!-- HERO SECTION -->

    <main>

        <section class="hero" id="home">

            <div class="container hero-content">

                <div class="hero-text">

                    <span class="eyebrow">
                        CORPORATE INFORMATION VERIFICATION
                    </span>

                    <h1>
                        Verify Indian Businesses
                        <span>With Confidence.</span>
                    </h1>

                    <p>
                        Validate Corporate Identity Numbers (CIN) and
                        Limited Liability Partnership Identification
                        Numbers (LLPIN) with a simple and informative
                        verification tool.
                    </p>

                    <a href="#checker" class="primary-button">
                        Start Verification →
                    </a>

                    <div class="hero-note">
                        Simple. Transparent. Informative.
                    </div>

                </div>

                <div class="hero-card">

                    <div class="card-top">
                        <span class="status-dot"></span>
                        Registration Checker
                    </div>

                    <div class="illustration-icon">
                        ✓
                    </div>

                    <h3>Know What You're Checking.</h3>

                    <p>
                        Understand registration formats, decode
                        company identifiers and explore available
                        registration information.
                    </p>

                    <div class="hero-card-footer">
                        CIN Verification
                        <span>+</span>
                        LLPIN Verification
                    </div>

                </div>

            </div>

        </section>

        <!-- CHECKER SECTION -->

        <section class="checker-section" id="checker">

            <div class="container">

                <div class="section-heading">

                    <span class="eyebrow">REGISTRATION LOOKUP</span>

                    <h2>
                        CIN & LLPIN Checker
                    </h2>

                    <p>
                        Enter one or multiple registration numbers.
                        Place each number on a separate line.
                    </p>

                </div>

                <div class="checker-card">

                    <div class="input-header">

                        <div>
                            <h3>Enter Registration Numbers</h3>

                            <p>
                                Supports CIN and LLPIN identifiers.
                            </p>
                        </div>

                        <span class="input-tag">
                            Multiple Entries Supported
                        </span>

                    </div>

                    <label for="registrationInput">
                        Registration Number(s)
                    </label>

                    <textarea
                        id="registrationInput"
                        placeholder="Example:&#10;L17110MH1973PLC019786&#10;AAA-1234"
                        rows="6"
                        spellcheck="false"
                    ></textarea>

                    <div class="input-hints">

                        <span>
                            CIN: 21 characters
                        </span>

                        <span>
                            LLPIN: 3 letters + 4 digits
                        </span>

                    </div>

                    <div class="example-buttons">

                        <span>Try an example:</span>

                        <button
                            type="button"
                            class="example-btn"
                            data-example="L17110MH1973PLC019786"
                        >
                            Sample CIN
                        </button>

                        <button
                            type="button"
                            class="example-btn"
                            data-example="AAA-1234"
                        >
                            Sample LLPIN
                        </button>

                    </div>

                    <div class="action-buttons">

                        <button
                            type="button"
                            id="checkButton"
                            class="primary-button"
                        >
                            Check Registration Numbers →
                        </button>

                        <button
                            type="button"
                            id="clearButton"
                            class="secondary-button"
                        >
                            Clear All
                        </button>

                    </div>

                    <p
                        id="inputError"
                        class="input-error"
                        role="alert"
                        aria-live="polite"
                    ></p>

                </div>

            </div>

        </section>

        <!-- RESULTS SECTION -->

        <section class="results-section" id="results">

            <div class="container">

                <div class="section-heading">

                    <span class="eyebrow">VERIFICATION REPORT</span>

                    <h2>Registration Results</h2>

                    <p>
                        Review the validation status and available
                        information for each entered identifier.
                    </p>

                </div>

                <!-- SUMMARY CARDS -->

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

                <!-- INDIVIDUAL RESULTS WILL APPEAR HERE -->

                <div
                    id="resultsContainer"
                    class="results-container"
                    aria-live="polite"
                >

                    <div class="empty-results">

                        <div class="empty-icon">⌕</div>

                        <h3>No Results Yet</h3>

                        <p>
                            Enter a CIN or LLPIN above and click
                            Check Registration Numbers to see results.
                        </p>

                    </div>

                </div>

                <p class="results-disclaimer">
                    Important: A valid registration number format
                    does not independently confirm that a company
                    or LLP is officially registered or currently active.
                    Official registration details require verification
                    against authoritative records.
                </p>

            </div>

        </section>

        <!-- HOW IT WORKS -->

        <section class="how-section" id="how-it-works">

            <div class="container">

                <div class="section-heading">

                    <span class="eyebrow">SIMPLE PROCESS</span>

                    <h2>How Does It Work?</h2>

                    <p>
                        Verify and understand registration identifiers
                        through three simple steps.
                    </p>

                </div>

                <div class="steps-grid">

                    <div class="step-card">

                        <div class="step-number">01</div>

                        <h3>Enter Your Number</h3>

                        <p>
                            Enter a Corporate Identity Number (CIN)
                            or Limited Liability Partnership
                            Identification Number (LLPIN).
                        </p>

                    </div>

                    <div class="step-card">

                        <div class="step-number">02</div>

                        <h3>Validate the Format</h3>

                        <p>
                            The checker identifies the number type,
                            examines its structure and highlights
                            any formatting errors.
                        </p>

                    </div>

                    <div class="step-card">

                        <div class="step-number">03</div>

                        <h3>View Your Results</h3>

                        <p>
                            Explore decoded information and available
                            company or LLP registration details.
                        </p>

                    </div>

                </div>

            </div>

        </section>

        <!-- INFORMATION SECTION -->

        <section class="about-section" id="about">

            <div class="container">

                <div class="section-heading">

                    <span class="eyebrow">UNDERSTANDING REGISTRATION</span>

                    <h2>What Are CIN and LLPIN?</h2>

                    <p>
                        Both identifiers are used to identify
                        registered business entities in India.
                    </p>

                </div>

                <div class="information-grid">

                    <div class="information-card">

                        <span class="info-label">CIN</span>

                        <h3>
                            Corporate Identity Number
                        </h3>

                        <p>
                            A unique 21-character identification
                            number assigned to companies registered
                            in India.
                        </p>

                        <ul>
                            <li>Identifies registered companies.</li>
                            <li>Contains information about listing status.</li>
                            <li>Contains a state code.</li>
                            <li>Contains the year of incorporation.</li>
                            <li>Contains the company classification.</li>
                        </ul>

                        <div class="format-example">
                            Example: L17110MH1973PLC019786
                        </div>

                    </div>

                    <div class="information-card">

                        <span class="info-label">LLPIN</span>

                        <h3>
                            Limited Liability Partnership
                            Identification Number
                        </h3>

                        <p>
                            A unique identification number assigned
                            to Limited Liability Partnerships
                            registered in India.
                        </p>

                        <ul>
                            <li>Identifies registered LLPs.</li>
                            <li>Follows a seven-character format.</li>
                            <li>Uses three letters followed by four digits.</li>
                            <li>Does not encode state or incorporation year.</li>
                            <li>Requires a record lookup for further details.</li>
                        </ul>

                        <div class="format-example">
                            Example: AAA-1234
                        </div>

                    </div>

                </div>

            </div>

        </section>

        <!-- FAQ SECTION -->

        <section class="faq-section" id="faq">

            <div class="container">

                <div class="section-heading">

                    <span class="eyebrow">COMMON QUESTIONS</span>

                    <h2>Frequently Asked Questions</h2>

                </div>

                <div class="faq-list">

                    <details class="faq-item">

                        <summary>
                            What is a CIN number?
                        </summary>

                        <p>
                            CIN stands for Corporate Identity Number.
                            It is a 21-character identification number
                            assigned to companies registered in India.
                        </p>

                    </details>

                    <details class="faq-item">

                        <summary>
                            What is an LLPIN?
                        </summary>

                        <p>
                            LLPIN stands for Limited Liability
                            Partnership Identification Number.
                            It identifies a registered LLP in India.
                        </p>

                    </details>

                    <details class="faq-item">

                        <summary>
                            Does a valid CIN format mean a company
                            is genuine?
                        </summary>

                        <p>
                            No. Format validation only checks whether
                            the identifier follows the expected
                            structure. Actual registration and status
                            must be confirmed using official records.
                        </p>

                    </details>

                    <details class="faq-item">

                        <summary>
                            Where can I officially verify a company?
                        </summary>

                        <p>
                            You can consult the Ministry of Corporate
                            Affairs (MCA), Government of India,
                            for official company and LLP information.
                        </p>

                        <a
                            href="https://www.mca.gov.in/"
                            target="_blank"
                            rel="noopener noreferrer"
                        >
                            Visit the MCA website →
                        </a>

                    </details>

                </div>

            </div>

        </section>

        <!-- FINAL CALL TO ACTION -->

        <section class="cta-section">

            <div class="container">

                <h2>
                    Know More About the Businesses You Check.
                </h2>

                <p>
                    Start understanding company and LLP
                    registration identifiers today.
                </p>

                <a href="#checker" class="primary-button">
                    Check a Registration Number →
                </a>

            </div>

        </section>

    </main>

    <!-- FOOTER -->

    <footer class="footer">

        <div class="container footer-content">

            <div>

                <a href="#" class="logo footer-logo">
                    <span class="logo-icon">F</span>
                    <span>FILESURE</span>
                </a>

                <p>
                    A simple platform for understanding
                    Indian business registration identifiers.
                </p>

            </div>

            <div class="footer-links">

                <a href="#home">Home</a>

                <a href="#checker">Checker</a>

                <a href="#about">About</a>

                <a href="https://www.mca.gov.in/"
                   target="_blank"
                   rel="noopener noreferrer">
                    Official MCA Website
                </a>

            </div>

        </div>

        <div class="container copyright">

            <p>
                © 2026 Filesure. All rights reserved.
            </p>

            <p>
                This tool is not an official government website.
                Registration information should be confirmed
                through authoritative records.
            </p>

        </div>

    </footer>

    <!-- JavaScript File -->

    <script src="script.js"></script>

</body>
</html>
```

## Step 2: Save your file

Press\:

- Windows: `Ctrl + S`
- Mac: `Command + S`

Make sure the filename is `index.html`\.

## Step 3: What have we created?

Our HTML currently contains these sections\:

| Section | Purpose |
|--------|--------|
| Header | Filesure logo and navigation |
| Hero | Introduces the platform |
| Checker | Input area for CIN and LLPIN |
| Results | Displays validation and company information |
| How it works | Explains the checking process |
| About | Explains CIN and LLPIN |
| FAQ | Answers common questions |
| Footer | Important links and disclaimer |

**Important\:** At this stage, the buttons and checker are only the HTML structure. They won't validate anything until we write JavaScript. The visual appearance will come from our CSS file.

## Your next task

1. Paste the code into `index.html`\.
2. Save it.
3. Make sure `style.css` and `script.js` are in the same folder.

Then send me a screenshot of your VS Code.

**Next, we'll build `style.css`** and turn this structure into a polished, professional Filesure website. We'll keep the design consistent across every section.

## User

Done give it a more corporate with nice typography spacing and colouring 
IT SHOULD WELL ESTABLISHED keeping all the things to make a CIN website look good

## Assistant

Log in to view this content.Perfect. Now we're going to give Filesure a much more established, corporate identity.

I want the website to feel like a genuine Indian corporate-information platform, rather than a student project. Think professional fintech, legal-tech and business-verification websites.

Our design direction\:

- **Primary colour\:** Deep navy blue.
- **Accent colour\:** Refined purple.
- **Background\:** Soft off-white.
- **Typography\:** Inter, with strong headings and readable body text.
- **Cards\:** Subtle borders, soft shadows and rounded corners.
- **Layout\:** Generous spacing, clear hierarchy and professional alignment.
- **Mobile\:** Fully responsive, including the checker and results.

# Step 2 – Your complete CSS code

Open `style.css` in VS Code.

Delete anything inside it and paste this entire code.

```css

/* =========================================
   FILESURE - CORPORATE DESIGN SYSTEM
   ========================================= */

:root {
    --primary: #25215B;
    --primary-dark: #191640;
    --accent: #7652C8;
    --accent-light: #F0EBFA;

    --background: #F7F8FC;
    --surface: #FFFFFF;

    --text: #20243A;
    --text-light: #687087;

    --border: #E6E8F0;

    --success: #16845B;
    --success-bg: #EAF7F0;

    --danger: #C44242;
    --danger-bg: #FFF0F0;

    --warning: #A66A16;
    --warning-bg: #FFF6E5;

    --shadow: 0 8px 30px rgba(32, 36, 58, 0.05);

    --radius: 12px;
    --transition: 0.25s ease;
}

/* =========================================
   GLOBAL RESET
   ========================================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 100px;
}

body {
    font-family: 'Inter', sans-serif;
    background: var(--surface);
    color: var(--text);
    line-height: 1.7;
    font-size: 15px;
    -webkit-font-smoothing: antialiased;
}

a {
    text-decoration: none;
    color: inherit;
}

button,
textarea {
    font-family: inherit;
}

button {
    cursor: pointer;
}

.container {
    width: min(1160px, 90%);
    margin: 0 auto;
}

/* =========================================
   HEADER AND NAVIGATION
   ========================================= */

.header {
    background: rgba(255, 255, 255, 0.96);
    border-bottom: 1px solid var(--border);
    position: sticky;
    top: 0;
    z-index: 1000;
    backdrop-filter: blur(14px);
}

.navbar {
    min-height: 78px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 30px;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--primary);
    font-size: 23px;
    font-weight: 800;
    letter-spacing: -1px;
}

.logo-icon {
    width: 36px;
    height: 36px;
    display: grid;
    place-items: center;
    background: var(--primary);
    color: white;
    border-radius: 9px;
    font-size: 20px;
    font-weight: 800;
}

.navigation {
    display: flex;
    align-items: center;
    gap: 32px;
}

.navigation a {
    color: var(--text-light);
    font-size: 13px;
    font-weight: 600;
    transition: var(--transition);
}

.navigation a:hover {
    color: var(--accent);
}

.nav-button {
    background: var(--primary);
    color: white;
    padding: 11px 20px;
    border-radius: 7px;
    font-size: 13px;
    font-weight: 600;
    transition: var(--transition);
}

.nav-button:hover {
    background: var(--accent);
    transform: translateY(-2px);
}

/* =========================================
   BUTTONS
   ========================================= */

.primary-button {
    display: inline-flex;
    justify-content: center;
    align-items: center;
    gap: 8px;

    background: var(--primary);
    color: white;

    border: none;
    border-radius: 8px;

    padding: 14px 23px;

    font-size: 14px;
    font-weight: 600;

    transition: var(--transition);
}

.primary-button:hover {
    background: var(--accent);
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(118, 82, 200, 0.18);
}

.secondary-button {
    background: white;
    border: 1px solid var(--border);
    color: var(--text);

    padding: 13px 21px;
    border-radius: 8px;

    font-size: 14px;
    font-weight: 600;

    transition: var(--transition);
}

.secondary-button:hover {
    background: var(--background);
    border-color: var(--accent);
}

/* =========================================
   HERO SECTION
   ========================================= */

.hero {
    background:
        radial-gradient(
            circle at 85% 20%,
            rgba(118, 82, 200, 0.09),
            transparent 30%
        ),
        linear-gradient(135deg, #F9FAFD, #F1F0FA);

    padding: 105px 0 110px;
    border-bottom: 1px solid var(--border);
}

.hero-content {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    align-items: center;
    gap: 85px;
}

.eyebrow {
    display: inline-block;
    color: var(--accent);

    font-size: 11px;
    font-weight: 800;

    letter-spacing: 1.7px;
    text-transform: uppercase;

    margin-bottom: 18px;
}

.hero h1 {
    color: var(--primary);

    font-size: clamp(38px, 5vw, 57px);
    font-weight: 800;

    letter-spacing: -2.7px;
    line-height: 1.16;

    max-width: 650px;
    margin-bottom: 24px;
}

.hero h1 span {
    display: block;
    color: var(--accent);
}

.hero-text > p {
    max-width: 550px;

    color: var(--text-light);
    font-size: 16px;

    line-height: 1.9;
    margin-bottom: 32px;
}

.hero-note {
    color: var(--text-light);
    font-size: 12px;
    font-weight: 500;
    margin-top: 18px;
}

/* HERO INFORMATION CARD */

.hero-card {
    background: white;
    padding: 35px;

    border: 1px solid var(--border);
    border-radius: 16px;

    box-shadow: 0 20px 60px rgba(37, 33, 91, 0.09);

    position: relative;
}

.card-top {
    display: flex;
    align-items: center;
    gap: 9px;

    color: var(--text-light);
    font-size: 12px;
    font-weight: 600;

    padding-bottom: 22px;
    border-bottom: 1px solid var(--border);
}

.status-dot {
    width: 8px;
    height: 8px;

    background: var(--success);
    border-radius: 50%;
}

.illustration-icon {
    width: 65px;
    height: 65px;

    display: grid;
    place-items: center;

    margin: 30px 0 22px;

    background: var(--accent-light);
    color: var(--accent);

    border-radius: 16px;
    font-size: 36px;
    font-weight: 700;
}

.hero-card h3 {
    color: var(--primary);
    font-size: 20px;
    margin-bottom: 12px;
    letter-spacing: -0.5px;
}

.hero-card > p {
    color: var(--text-light);
    font-size: 13px;
    line-height: 1.9;
}

.hero-card-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;

    margin-top: 27px;
    padding-top: 20px;

    border-top: 1px solid var(--border);

    color: var(--text);
    font-size: 11px;
    font-weight: 700;
}

.hero-card-footer span {
    color: var(--accent);
    font-size: 19px;
}

/* =========================================
   SECTION HEADINGS
   ========================================= */

.section-heading {
    text-align: center;
    max-width: 690px;

    margin: 0 auto 50px;
}

.section-heading h2 {
    color: var(--primary);

    font-size: clamp(27px, 3vw, 36px);
    font-weight: 800;

    letter-spacing: -1.3px;
    line-height: 1.3;

    margin-bottom: 13px;
}

.section-heading p {
    color: var(--text-light);
    font-size: 14px;
    line-height: 1.8;
}

/* =========================================
   CIN CHECKER SECTION
   ========================================= */

.checker-section {
    background: white;
    padding: 100px 0;
}

.checker-card {
    max-width: 850px;
    margin: 0 auto;

    padding: 38px;

    background: white;
    border: 1px solid var(--border);
    border-radius: 15px;

    box-shadow: var(--shadow);
}

.input-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 15px;

    margin-bottom: 30px;
}

.input-header h3 {
    color: var(--primary);
    font-size: 19px;
    margin-bottom: 5px;
}

.input-header p {
    color: var(--text-light);
    font-size: 12px;
}

.input-tag {
    padding: 7px 12px;

    background: var(--accent-light);
    color: var(--accent);

    border-radius: 6px;

    font-size: 10px;
    font-weight: 700;
    white-space: nowrap;
}

.checker-card label {
    display: block;
    margin-bottom: 10px;

    color: var(--text);
    font-size: 13px;
    font-weight: 700;
}

.checker-card textarea {
    width: 100%;
    min-height: 155px;

    resize: vertical;

    padding: 18px;

    border: 1px solid #DDE0EB;
    border-radius: 9px;

    background: #FCFCFE;
    color: var(--text);

    font-size: 13px;
    line-height: 2;

    outline: none;
    transition: var(--transition);
}

.checker-card textarea:focus {
    border-color: var(--accent);
    background: white;

    box-shadow: 0 0 0 4px rgba(118, 82, 200, 0.09);
}

.checker-card textarea::placeholder {
    color: #A5A9B8;
}

.input-hints {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;

    gap: 10px;
    margin-top: 12px;

    color: var(--text-light);
    font-size: 11px;
}

.example-buttons {
    display: flex;
    flex-wrap: wrap;
    align-items: center;

    gap: 10px;
    margin-top: 27px;
}

.example-buttons > span {
    color: var(--text-light);
    font-size: 12px;
    font-weight: 600;
}

.example-btn {
    padding: 8px 13px;

    border: 1px solid var(--border);
    border-radius: 6px;

    background: white;
    color: var(--primary);

    font-size: 11px;
    font-weight: 600;

    transition: var(--transition);
}

.example-btn:hover {
    background: var(--accent-light);
    border-color: var(--accent);
    color: var(--accent);
}

.action-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;

    margin-top: 30px;
}

.input-error {
    color: var(--danger);
    font-size: 12px;
    margin-top: 14px;
}

/* =========================================
   RESULTS DASHBOARD
   ========================================= */

.results-section {
    padding: 100px 0;
    background: var(--background);
}

.summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;

    margin-bottom: 30px;
}

.summary-card {
    background: white;

    border: 1px solid var(--border);
    border-radius: 11px;

    padding: 25px;

    box-shadow: 0 3px 15px rgba(32, 36, 58, 0.025);
}

.summary-card span {
    color: var(--text-light);
    font-size: 12px;
    font-weight: 600;
}

.summary-card h3 {
    color: var(--primary);
    font-size: 32px;
    font-weight: 800;

    margin-top: 8px;
    letter-spacing: -1px;
}

.results-container {
    display: flex;
    flex-direction: column;
    gap: 18px;
}

.empty-results {
    background: white;
    border: 1px dashed #CDD1DF;

    border-radius: 12px;

    padding: 55px 25px;
    text-align: center;
}

.empty-icon {
    width: 55px;
    height: 55px;

    display: grid;
    place-items: center;

    background: var(--accent-light);
    color: var(--accent);

    border-radius: 50%;

    margin: 0 auto 20px;

    font-size: 30px;
}

.empty-results h3 {
    color: var(--primary);
    font-size: 18px;
    margin-bottom: 9px;
}

.empty-results p {
    color: var(--text-light);
    font-size: 13px;
    max-width: 450px;
    margin: auto;
}

.results-disclaimer {
    background: #F0EFF8;

    border-left: 3px solid var(--accent);
    border-radius: 5px;

    padding: 17px 20px;

    margin-top: 25px;

    color: #5C5B73;
    font-size: 12px;
    line-height: 1.8;
}

/* =========================================
   RESULT CARD STYLES
   Used by JavaScript later
   ========================================= */

.result-card {
    background: white;

    border: 1px solid var(--border);
    border-radius: 12px;

    padding: 25px;

    box-shadow: var(--shadow);
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 12px;

    padding-bottom: 18px;
    border-bottom: 1px solid var(--border);
}

.result-card-header h3 {
    color: var(--primary);
    font-size: 16px;
    overflow-wrap: anywhere;
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;

    padding-top: 22px;
}

.result-detail {
    display: flex;
    flex-direction: column;
    gap: 5px;
}

.result-detail span {
    color: var(--text-light);
    font-size: 11px;
    font-weight: 600;
}

.result-detail strong {
    color: var(--text);
    font-size: 13px;
    overflow-wrap: anywhere;
}

.result-status {
    display: inline-flex;
    align-items: center;

    padding: 6px 11px;

    border-radius: 5px;

    font-size: 11px;
    font-weight: 700;
}

.status-valid {
    color: var(--success);
    background: var(--success-bg);
}

.status-invalid {
    color: var(--danger);
    background: var(--danger-bg);
}

.status-warning {
    color: var(--warning);
    background: var(--warning-bg);
}

/* =========================================
   HOW IT WORKS
   ========================================= */

.how-section {
    background: white;
    padding: 100px 0;
}

.steps-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

.step-card {
    padding: 30px;

    border: 1px solid var(--border);
    border-radius: 12px;

    background: white;

    transition: var(--transition);
}

.step-card:hover {
    transform: translateY(-5px);

    border-color: #C9B9ED;

    box-shadow: var(--shadow);
}

.step-number {
    display: grid;
    place-items: center;

    width: 48px;
    height: 48px;

    margin-bottom: 22px;

    border-radius: 10px;

    background: var(--accent-light);
    color: var(--accent);

    font-size: 16px;
    font-weight: 800;
}

.step-card h3 {
    color: var(--primary);
    font-size: 17px;
    margin-bottom: 12px;
}

.step-card p {
    color: var(--text-light);
    font-size: 13px;
    line-height: 1.9;
}

/* =========================================
   ABOUT / INFORMATION SECTION
   ========================================= */

.about-section {
    padding: 100px 0;
    background: var(--background);
}

.information-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
}

.information-card {
    padding: 35px;

    background: white;

    border: 1px solid var(--border);
    border-radius: 13px;

    box-shadow: var(--shadow);

    transition: var(--transition);
}

.information-card:hover {
    border-color: #C9B9ED;
    transform: translateY(-3px);
}

.info-label {
    display: inline-block;

    padding: 6px 12px;

    border-radius: 5px;

    background: var(--accent-light);
    color: var(--accent);

    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1px;

    margin-bottom: 20px;
}

.information-card h3 {
    color: var(--primary);

    font-size: 20px;
    line-height: 1.5;

    margin-bottom: 15px;
}

.information-card p {
    color: var(--text-light);
    font-size: 13px;
    line-height: 1.9;
}

.information-card ul {
    padding-left: 19px;
    margin: 22px 0;

    color: var(--text);
    font-size: 12px;
}

.information-card li {
    padding: 5px 0;
}

.format-example {
    padding: 13px;

    background: var(--background);

    border: 1px solid var(--border);
    border-radius: 7px;

    color: var(--primary);

    font-size: 11px;
    font-weight: 600;

    overflow-wrap: anywhere;
}

/* =========================================
   FAQ SECTION
   ========================================= */

.faq-section {
    background: white;
    padding: 100px 0;
}

.faq-list {
    max-width: 800px;
    margin: 0 auto;
}

.faq-item {
    padding: 22px 5px;

    border-bottom: 1px solid var(--border);
}

.faq-item summary {
    color: var(--primary);

    font-size: 14px;
    font-weight: 700;

    cursor: pointer;
    list-style: none;

    position: relative;
    padding-right: 35px;
}

.faq-item summary::-webkit-details-marker {
    display: none;
}

.faq-item summary::after {
    content: "+";

    position: absolute;
    right: 5px;
    top: -5px;

    color: var(--accent);
    font-size: 22px;
}

.faq-item[open] summary::after {
    content: "−";
}

.faq-item p {
    color: var(--text-light);

    font-size: 13px;
    line-height: 1.9;

    margin-top: 16px;
}

.faq-item a {
    display: inline-block;

    color: var(--accent);

    font-size: 12px;
    font-weight: 700;

    margin-top: 12px;
}

/* =========================================
   CALL TO ACTION
   ========================================= */

.cta-section {
    padding: 75px 0;

    background:
        linear-gradient(
            115deg,
            var(--primary-dark),
            #393071
        );

    text-align: center;
    color: white;
}

.cta-section h2 {
    max-width: 650px;
    margin: 0 auto 15px;

    font-size: clamp(25px, 3vw, 34px);
    line-height: 1.4;
    letter-spacing: -1px;
}

.cta-section p {
    color: #D2D0E7;
    font-size: 14px;

    margin-bottom: 28px;
}

.cta-section .primary-button {
    background: white;
    color: var(--primary);
}

.cta-section .primary-button:hover {
    background: var(--accent-light);
}

/* =========================================
   FOOTER
   ========================================= */

.footer {
    background: #171831;
    color: white;

    padding: 55px 0 25px;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    gap: 50px;

    padding-bottom: 40px;
}

.footer-logo {
    color: white;
}

.footer-logo .logo-icon {
    background: var(--accent);
}

.footer-content > div:first-child p {
    max-width: 340px;

    color: #A8AAC1;

    font-size: 12px;
    line-height: 1.9;

    margin-top: 17px;
}

.footer-links {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 24px;
}

.footer-links a {
    color: #C6C7D7;
    font-size: 12px;

    transition: var(--transition);
}

.footer-links a:hover {
    color: white;
}

.copyright {
    border-top: 1px solid rgba(255,255,255,0.12);

    padding-top: 22px;

    display: flex;
    justify-content: space-between;
    gap: 20px;
    flex-wrap: wrap;
}

.copyright p {
    color: #999BB2;
    font-size: 10px;
    line-height: 1.8;
}

/* =========================================
   RESPONSIVE DESIGN - TABLETS
   ========================================= */

@media (max-width: 900px) {

    .navigation {
        gap: 18px;
    }

    .hero-content {
        gap: 40px;
    }

    .hero h1 {
        font-size: 43px;
    }

    .hero-card {
        padding: 25px;
    }

}

/* =========================================
   RESPONSIVE DESIGN - MOBILE
   ========================================= */

@media (max-width: 700px) {

    .container {
        width: 90%;
    }

    .navbar {
        min-height: 70px;
        gap: 10px;
    }

    .logo {
        font-size: 19px;
    }

    .logo-icon {
        width: 32px;
        height: 32px;
        font-size: 17px;
    }

    .navigation {
        display: none;
    }

    .nav-button {
        padding: 10px 13px;
        font-size: 11px;
    }

    /* HERO */

    .hero {
        padding: 70px 0;
    }

    .hero-content {
        grid-template-columns: 1fr;
        gap: 40px;
    }

    .hero h1 {
        font-size: 40px;
        letter-spacing: -1.8px;
    }

    .hero-text > p {
        font-size: 14px;
    }

    .hero-card {
        padding: 25px;
    }

    /* SECTIONS */

    .checker-section,
    .results-section,
    .how-section,
    .about-section,
    .faq-section {
        padding: 70px 0;
    }

    .section-heading {
        margin-bottom: 35px;
    }

    .section-heading h2 {
        font-size: 27px;
    }

    .section-heading p {
        font-size: 13px;
    }

    /* CHECKER */

    .checker-card {
        padding: 23px 18px;
    }

    .input-header {
        flex-direction: column;
    }

    .input-hints {
        flex-direction: column;
    }

    .action-buttons {
        flex-direction: column;
    }

    .action-buttons button {
        width: 100%;
    }

    /* RESULTS */

    .summary-grid {
        grid-template-columns: 1fr;
        gap: 12px;
    }

    .summary-card {
        padding: 20px;
    }

    .summary-card h3 {
        font-size: 27px;
    }

    .result-card {
        padding: 19px;
    }

    .result-details {
        grid-template-columns: 1fr;
        gap: 15px;
    }

    /* INFORMATION */

    .steps-grid,
    .information-grid {
        grid-template-columns: 1fr;
        gap: 17px;
    }

    .step-card,
    .information-card {
        padding: 25px;
    }

    /* FOOTER */

    .footer-content {
        flex-direction: column;
        gap: 30px;
    }

    .footer-links {
        flex-direction: column;
        align-items: flex-start;
        gap: 14px;
    }

    .copyright {
        flex-direction: column;
        gap: 12px;
    }

}

/* =========================================
   SMALL MOBILE SCREENS
   ========================================= */

@media (max-width: 380px) {

    .hero h1 {
        font-size: 34px;
    }

    .logo {
        font-size: 17px;
    }

    .nav-button {
        padding: 9px 10px;
        font-size: 10px;
    }

    .example-buttons {
        align-items: flex-start;
    }

    .checker-card {
        padding: 18px 14px;
    }

}
```

## Step 3 – Save and preview your website

1. Press `Ctrl + S` \(Windows) or `Command + S` \(Mac).
2. Open your `index.html`\.
3. Right-click inside the file.
4. Select **Open with Live Server** if you have the Live Server extension installed.

If you don't have Live Server, you can install it through the VS Code Extensions tab.



## What our design should now look like



**Corporate homepage**

Strong typography, navy branding and generous whitespace.



**Verification dashboard**

Structured cards and clear information presentation.

## One important thing before moving ahead

Our CSS has also prepared styling for the result cards, including\:

- Valid format.
- Invalid format.
- Warning status.
- Company information.
- LLP information.

This will help us maintain the same corporate design when we connect JavaScript.

(Next milestone) **JavaScript – The actual CIN and LLPIN checking engine.**

After you save the CSS, send me a screenshot of the website running in your browser. I want to check the appearance before we move to the functionality, so we can correct any design issues early.

## User

I can’t open my website

## Assistant

Don't worry\! We'll get it open. ❤️

Since you're using VS Code, let's try the easiest method.

## Step 1 – Check your files

Open VS Code and look at the left-hand Explorer panel.

You should see\:

**FILESURE-CIN-CHECKER**

index.html

style.css

script.js

## Step 2 – Install Live Server


1. Click the Extensions icon on the left side of VS Code.
2. Search for **Live Server**\.
3. Find the extension by Ritwick Dey.
4. Click Install.

## Step 3 – Open your website

1. Go back to the Explorer.
2. Click `index.html`\.
3. Right-click inside the code.
4. Select **Open with Live Server**\.

Your website should open in Chrome or your default browser.

You should see your Filesure homepage\!

---

## If it still doesn't open

Tell me one thing\:

**What exactly is happening?**

I cannot find Open with Live Server.

I click it, but nothing happens.

My browser opens but shows an error.

I cannot find index.html.

I'm using a different device.

[Submit]

**You can also send me a screenshot of your VS Code screen.** I'll tell you exactly where to click, step by step.

## Assistant

Perfect\! You're in the correct place. 😊

I can see **Live Server by Ritwick Dey** at the very top of your screen.

### Do this now\:

1. Click the blue **Install** button next to Live Server (the first result).
2. Wait until installation finishes.
3. The button should change to **Disable** or **Uninstall**\.



### After installation

1. Go back to your `index.html` tab.
2. Right-click anywhere inside the HTML code.
3. Click **Open with Live Server**\.

Your browser should automatically open the Filesure website.

**One thing\:** Your screenshot shows an older website's HTML title (`Amazing Melbourne...`\) in the code. Make sure you have replaced the old HTML with our new Filesure HTML code before opening it.

Install Live Server first and send me your next screenshot. We'll take it one step at a time\! ❤️

## User

Oh thank you very much

## Assistant

You're most welcome\! ❤️

We're building Filesure together, and we'll make sure it looks professional, works properly and meets every requirement in the assignment.

One step at a time. You've got this\! 🌷

## Assistant

OH, IT'S WORKING\! 😭❤️

Your Filesure website is officially running in the browser\!

I can see\:

- The Filesure branding and navigation are displaying correctly.
- The navy and purple corporate colour scheme is working.
- The typography and spacing look clean.
- The hero section and registration checker introduction are displaying properly.

(Website successfully opened)

And honestly, the first impression looks professional. We're off to a good start\!

**One clarification\:** You're currently viewing the website locally on your laptop. We will publish it online later so anyone can access it.

## Our next step: Make the website actually work

Right now, the website is visually ready, but the checker doesn't validate numbers yet.

Next, we'll build `script.js` to handle\:

1. CIN format validation.
2. LLPIN format validation.
3. Identifying exactly what is wrong with an invalid number.
4. Decoding the CIN into state, year, listing status and company type.
5. Checking multiple numbers together.
6. Displaying results in our dashboard.

We'll also distinguish between a correctly formatted number and a company whose registration is officially verified.

**For now, keep your website open. We're moving to the most important part: the actual checking engine\!** 🌷

## User

Okay send me the code

## Assistant

Log in to view this content.Now we're moving to the most important part of Filesure: **the JavaScript checking engine.**

This is what will make your website functional instead of just looking good.

We'll make sure it handles the requirements in your assignment\:

- Recognises CIN and LLPIN.
- Checks whether the format is valid.
- Explains exactly what is wrong when a number is invalid.
- Decodes CIN information, including state, incorporation year, listing status and company type.
- Accepts multiple numbers, one per line.
- Displays results in your dashboard.
- Handles empty inputs and unusually long inputs.

# Step 3 – JavaScript code

Open your `script.js` file in VS Code.

Delete everything inside it and paste this complete code.

```javascript

/* =====================================================
   FILESURE - CIN & LLPIN VALIDATION ENGINE
   ===================================================== */

/* =====================================================
   1. STATE CODE DATABASE
   ===================================================== */

const stateCodes = {
    AN: "Andaman and Nicobar Islands",
    AP: "Andhra Pradesh",
    AR: "Arunachal Pradesh",
    AS: "Assam",
    BR: "Bihar",
    CH: "Chandigarh",
    CG: "Chhattisgarh",
    DD: "Daman and Diu",
    DL: "Delhi",
    GA: "Goa",
    GJ: "Gujarat",
    HR: "Haryana",
    HP: "Himachal Pradesh",
    JK: "Jammu and Kashmir",
    JH: "Jharkhand",
    KA: "Karnataka",
    KL: "Kerala",
    LD: "Lakshadweep",
    MP: "Madhya Pradesh",
    MH: "Maharashtra",
    MN: "Manipur",
    ML: "Meghalaya",
    MZ: "Mizoram",
    NL: "Nagaland",
    OD: "Odisha",
    OR: "Odisha (legacy code)",
    PY: "Puducherry",
    PB: "Punjab",
    RJ: "Rajasthan",
    SK: "Sikkim",
    TN: "Tamil Nadu",
    TS: "Telangana",
    TR: "Tripura",
    UP: "Uttar Pradesh",
    UK: "Uttarakhand",
    WB: "West Bengal"
};

/* =====================================================
   2. COMPANY CLASSIFICATION DATABASE
   ===================================================== */

const companyTypes = {
    PLC: "Public Limited Company",
    PTC: "Private Limited Company",
    GOI: "Government Company"
};

/* =====================================================
   3. GET WEBSITE ELEMENTS
   ===================================================== */

const registrationInput =
    document.getElementById("registrationInput");

const checkButton =
    document.getElementById("checkButton");

const clearButton =
    document.getElementById("clearButton");

const resultsContainer =
    document.getElementById("resultsContainer");

const inputError =
    document.getElementById("inputError");

const totalCount =
    document.getElementById("totalCount");

const validCount =
    document.getElementById("validCount");

const invalidCount =
    document.getElementById("invalidCount");

/* =====================================================
   4. CIN VALIDATION
   ===================================================== */

/*
   CIN structure:

   Character 1       = Listing status (L / U)
   Characters 2-6    = Industry code (5 digits)
   Characters 7-8    = State code
   Characters 9-12   = Incorporation year
   Characters 13-15  = Company classification
   Characters 16-21  = Registration number
*/

function validateCIN(cin) {

    const errors = [];

    // Check total length
    if (cin.length !== 21) {

        errors.push(
            `CIN must contain exactly 21 characters. Your input has ${cin.length} characters.`
        );

    }

    // Stop structural decoding if length is incorrect
    if (cin.length !== 21) {

        return {
            valid: false,
            errors: errors
        };

    }

    // Check first character
    if (!["L", "U"].includes(cin[0])) {

        errors.push(
            "The first character must be L (Listed) or U (Unlisted)."
        );

    }

    // Check industry code
    if (!/^\d{5}$/.test(cin.slice(1, 6))) {

        errors.push(
            "Characters 2-6 must contain a five-digit industry code."
        );

    }

    // Check state code
    const stateCode = cin.slice(6, 8);

    if (!stateCodes[stateCode]) {

        errors.push(
            `Invalid or unrecognised state code: ${stateCode}.`
        );

    }

    // Check incorporation year
    const year = cin.slice(8, 12);

    const currentYear = new Date().getFullYear();

    if (!/^\d{4}$/.test(year)) {

        errors.push(
            "Characters 9-12 must contain a four-digit incorporation year."
        );

    } else if (
        Number(year) < 1850 ||
        Number(year) > currentYear
    ) {

        errors.push(
            `The incorporation year ${year} is outside the accepted range.`
        );

    }

    // Check company classification
    const classification = cin.slice(12, 15);

    if (!/^[A-Z]{3}$/.test(classification)) {

        errors.push(
            "Characters 13-15 must contain a three-letter company classification."
        );

    }

    // Check registration number
    const registrationNumber = cin.slice(15, 21);

    if (!/^\d{6}$/.test(registrationNumber)) {

        errors.push(
            "The final six characters must be numeric."
        );

    }

    return {
        valid: errors.length === 0,
        errors: errors,

        data: {

            listingStatus:
                cin[0] === "L"
                    ? "Listed"
                    : "Unlisted",

            industryCode:
                cin.slice(1, 6),

            state:
                stateCodes[stateCode] || "Unrecognised",

            stateCode:
                stateCode,

            year:
                year,

            classification:
                classification,

            companyType:
                companyTypes[classification] ||
                "Classification code requires confirmation",

            registrationNumber:
                registrationNumber

        }

    };

}

/* =====================================================
   5. LLPIN VALIDATION
   ===================================================== */

/*
   LLPIN format used for this checker:

   AAA-1234

   First 3 characters = Letters
   Last 4 characters  = Numbers

   Hyphen is optional.
*/

function validateLLPIN(llpin) {

    const normalized = llpin.replace(/-/g, "");

    const errors = [];

    if (normalized.length !== 7) {

        errors.push(
            `LLPIN must contain seven characters excluding the optional hyphen. Your input has ${normalized.length}.`
        );

    }

    if (normalized.length === 7) {

        if (!/^[A-Z]{3}$/.test(normalized.slice(0, 3))) {

            errors.push(
                "The first three characters of LLPIN must be letters."
            );

        }

        if (!/^\d{4}$/.test(normalized.slice(3, 7))) {

            errors.push(
                "The final four characters of LLPIN must be numbers."
            );

        }

    }

    return {

        valid: errors.length === 0,

        errors: errors,

        data: {

            entityType: "Limited Liability Partnership",

            registrationNumber: normalized,

            state: "Not encoded in LLPIN",

            year: "Not encoded in LLPIN",

            listingStatus: "Not applicable",

            companyType: "LLP"

        }

    };

}

/* =====================================================
   6. IDENTIFY REGISTRATION NUMBER TYPE
   ===================================================== */

function identifyNumber(value) {

    const cleaned = value.toUpperCase();

    // CIN has 21 characters
    if (cleaned.length === 21) {

        return "CIN";

    }

    // Seven characters, optionally with a hyphen
    if (/^[A-Z]{3}-?\d{4}$/.test(cleaned)) {

        return "LLPIN";

    }

    // Likely malformed CIN
    if (/^[LU0-9A-Z]+$/.test(cleaned)) {

        return "CIN";

    }

    // Likely malformed LLPIN
    if (/^[A-Z]{2,4}-?\d{1,5}$/.test(cleaned)) {

        return "LLPIN";

    }

    return "UNKNOWN";

}

/* =====================================================
   7. CREATE HTML ELEMENT SAFELY
   ===================================================== */

function createElement(tag, className, text) {

    const element = document.createElement(tag);

    if (className) {

        element.className = className;

    }

    if (text !== undefined) {

        element.textContent = text;

    }

    return element;

}

/* =====================================================
   8. CREATE RESULT DETAIL
   ===================================================== */

function createDetail(label, value) {

    const detail = createElement(
        "div",
        "result-detail"
    );

    const title = createElement(
        "span",
        "",
        label
    );

    const content = createElement(
        "strong",
        "",
        value
    );

    detail.appendChild(title);
    detail.appendChild(content);

    return detail;

}

/* =====================================================
   9. DISPLAY INDIVIDUAL RESULT
   ===================================================== */

function displayResult(number, type, result) {

    const card = createElement(
        "div",
        "result-card"
    );

    // Result heading

    const header = createElement(
        "div",
        "result-card-header"
    );

    const heading = createElement(
        "h3",
        "",
        number
    );

    const status = createElement(
        "span",
        "result-status"
    );

    if (result.valid) {

        status.textContent = "Valid Format";

        status.classList.add("status-valid");

    } else {

        status.textContent = "Invalid Format";

        status.classList.add("status-invalid");

    }

    header.appendChild(heading);
    header.appendChild(status);

    card.appendChild(header);

    // Result details

    const details = createElement(
        "div",
        "result-details"
    );

    details.appendChild(
        createDetail(
            "Identifier Type",
            type === "CIN"
                ? "Company"
                : type === "LLPIN"
                    ? "LLP"
                    : "Unknown"
        )
    );

    details.appendChild(
        createDetail(
            "Format Status",
            result.valid
                ? "Valid"
                : "Invalid"
        )
    );

    if (result.valid) {

        if (type === "CIN") {

            details.appendChild(
                createDetail(
                    "Listing Status",
                    result.data.listingStatus
                )
            );

            details.appendChild(
                createDetail(
                    "State",
                    `${result.data.state} (${result.data.stateCode})`
                )
            );

            details.appendChild(
                createDetail(
                    "Year of Incorporation",
                    result.data.year
                )
            );

            details.appendChild(
                createDetail(
                    "Company Type",
                    result.data.companyType
                )
            );

            details.appendChild(
                createDetail(
                    "Industry Code",
                    result.data.industryCode
                )
            );

            details.appendChild(
                createDetail(
                    "Registration Number",
                    result.data.registrationNumber
                )
            );

        }

        if (type === "LLPIN") {

            details.appendChild(
                createDetail(
                    "Entity",
                    "Limited Liability Partnership"
                )
            );

            details.appendChild(
                createDetail(
                    "Registration Number",
                    result.data.registrationNumber
                )
            );

            details.appendChild(
                createDetail(
                    "State",
                    "Requires official record lookup"
                )
            );

            details.appendChild(
                createDetail(
                    "Year of Incorporation",
                    "Requires official record lookup"
                )
            );

        }

    } else {

        // Display exact validation errors

        const errorBox = createElement(
            "div",
            "result-detail"
        );

        const errorTitle = createElement(
            "span",
            "",
            "What is wrong?"
        );

        errorBox.appendChild(errorTitle);

        result.errors.forEach(error => {

            const errorText = createElement(
                "strong",
                "",
                "• " + error
            );

            errorBox.appendChild(errorText);

        });

        details.appendChild(errorBox);

    }

    card.appendChild(details);

    // Official verification notice

    const notice = createElement(
        "p",
        "results-disclaimer"
    );

    notice.textContent = result.valid
        ? "Format validation successful. Official company registration, existence and current status have not been confirmed against MCA records."
        : "This identifier does not pass the format checks. Correct the errors before attempting an official record lookup.";

    card.appendChild(notice);

    resultsContainer.appendChild(card);

}

/* =====================================================
   10. CHECK ALL REGISTRATION NUMBERS
   ===================================================== */

function checkRegistrations() {

    const input = registrationInput.value.trim();

    inputError.textContent = "";

    resultsContainer.innerHTML = "";

    // Empty input validation

    if (!input) {

        inputError.textContent =
            "Please enter at least one CIN or LLPIN.";

        return;

    }

    // Split input into separate lines

    const numbers = input
        .split(/\r?\n/)
        .map(number => number.trim())
        .filter(number => number !== "");

    // Prevent extremely large submissions

    if (numbers.length > 100) {

        inputError.textContent =
            "You can check a maximum of 100 registration numbers at a time.";

        return;

    }

    // Check each number

    let total = 0;

    let valid = 0;

    let invalid = 0;

    numbers.forEach(number => {

        total++;

        const cleaned = number.toUpperCase();

        const type = identifyNumber(cleaned);

        let result;

        if (type === "CIN") {

            result = validateCIN(cleaned);

        } else if (type === "LLPIN") {

            result = validateLLPIN(cleaned);

        } else {

            result = {

                valid: false,

                errors: [
                    "Unrecognised identifier. Enter a CIN or LLPIN in the expected format."
                ]

            };

        }

        if (result.valid) {

            valid++;

        } else {

            invalid++;

        }

        displayResult(
            cleaned,
            type,
            result
        );

    });

    // Update summary cards

    totalCount.textContent = total;

    validCount.textContent = valid;

    invalidCount.textContent = invalid;

    // Scroll to results

    document.getElementById("results").scrollIntoView({

        behavior: "smooth",

        block: "start"

    });

}

/* =====================================================
   11. CLEAR INPUT AND RESULTS
   ===================================================== */

function clearAll() {

    registrationInput.value = "";

    inputError.textContent = "";

    resultsContainer.innerHTML = "";

    totalCount.textContent = "0";

    validCount.textContent = "0";

    invalidCount.textContent = "0";

    // Restore empty state

    const empty = createElement(
        "div",
        "empty-results"
    );

    const icon = createElement(
        "div",
        "empty-icon",
        "⌕"
    );

    const heading = createElement(
        "h3",
        "",
        "No Results Yet"
    );

    const paragraph = createElement(
        "p",
        "",
        "Enter a CIN or LLPIN above and click Check Registration Numbers to see results."
    );

    empty.appendChild(icon);

    empty.appendChild(heading);

    empty.appendChild(paragraph);

    resultsContainer.appendChild(empty);

}

/* =====================================================
   12. EXAMPLE BUTTONS
   ===================================================== */

document.querySelectorAll(".example-btn").forEach(button => {

    button.addEventListener("click", function() {

        const example = this.dataset.example;

        registrationInput.value = example;

        inputError.textContent = "";

    });

});

/* =====================================================
   13. BUTTON EVENT LISTENERS
   ===================================================== */

checkButton.addEventListener(
    "click",
    checkRegistrations
);

clearButton.addEventListener(
    "click",
    clearAll
);

/* =====================================================
   14. INITIALISE WEBSITE
   ===================================================== */

console.log(
    "Filesure CIN & LLPIN Checker is ready."
);

</script>
```

## Step 4 – Save and refresh

1. Press `Ctrl + S`\.
2. Go to your browser.
3. Refresh the Filesure website.
4. Scroll down to the CIN &amp; LLPIN Checker.
5. Click the **Sample CIN** button.
6. Click **Check Registration Numbers**\.

You should now see a results card containing the decoded CIN information.

## Step 5 – Test your website

Try these examples one by one.

**Test 1 – Sample CIN**

`L17110MH1973PLC019786` [Copy]

(Expected: Valid format)

---

**Test 2 – Sample LLPIN**

`AAA-1234` [Copy]

(Expected: Valid format)

---

**Test 3 – Incorrect CIN**

`L17110MH1973PLC123` [Copy]

(Expected: Invalid – incorrect length)

---

**Test 4 – Empty input**

Leave the input box blank and click Check.

(Expected: Please enter at least one CIN or LLPIN.)

## Important: What this version does and doesn't do

This is our first working validation engine. It checks the identifier structure and decodes information contained in a CIN.

It does **not** yet connect to the Ministry of Corporate Affairs database. Therefore, it cannot confirm whether a company exists, is currently active, or is officially listed. The sample LLPIN is a format example, not a confirmed registration.

We will need an authoritative data source for those actual company-record fields.

---

## Your next task

Run these tests and send me a screenshot of your results.

I especially want to see whether\:

- The valid CIN displays its state and year.
- The LLPIN is recognised.
- The invalid CIN explains the error.

**We'll test and fix this version before adding any more features.** ❤️

## User

I want to change the colour palette of the website it’s tooo white with little bit of blue here and there 
Make it with the theme PINK and a contrast so it gets know that is made by a girl 
MAKE IT MORE GIRLY 
Add features and animations as such too

## Assistant

GIRLLLL, YES\! 💗 We need to give Filesure a complete makeover.

I don't want it to look like a basic white corporate template. I want it to look like a **premium, feminine fintech / business-tech platform**\: elegant pinks, beautiful typography, sophisticated contrast, subtle animations and a polished dashboard.

Think: **luxury pink + burgundy + soft blush + champagne.**

Not childish pink. Not an overload of flowers. Feminine, confident and professional.

# 1\. New Filesure visual identity

# Blush Pink

\#FCE7F0

# Rose Pink

\#E9A7C1

# Berry

\#AD4775

# Deep Plum

\#351B30

# Warm Ivory

\#FFF9F6

# Champagne

\#D8B98A

# 2\. What I want to add



**Premium landing page**

Blush background, plum typography, pink gradient buttons and elegant hero section.

---



**Beautiful verification dashboard**

Pink result cards, green valid indicators, red error indicators and summary statistics.

---



**Glassmorphism and gradients**

Translucent cards, soft shadows, gradient borders and subtle background effects.

---



**Animations**

Smooth page entrances, button hover effects, animated counters, floating decorative elements and loading animations.

# 3\. Additional features

I also want to improve the functionality\:

- Dark/light theme toggle.
- Copy registration number and results.
- Download verification results as CSV.
- Search history during the current session.
- Progress indicator while checking multiple numbers.
- Individual CIN and LLPIN filters.
- Mobile-friendly navigation.
- Toast notifications for successful actions.
- Animated validation results.

One important distinction: official company verification will require an MCA data source or API. We won't falsely label a format-valid CIN as an officially verified company.

# 4\. Let's implement the makeover

Before I give you the new CSS, I need to see your existing styling so that I don't accidentally break the website or overwrite something important.

**Please open `style.css` in VS Code and send me a screenshot or paste its entire code here.**

We'll replace the styling properly, preserve your working JavaScript, and then add the new features one by one.

Our goal is a website that looks like a real premium technology company built it. 💗

## User

Yes remember  THE MAIN GOAL of the website

## Assistant

Absolutely\! 💗 The **main purpose of Filesure comes first, always.** The pink theme, animations and beautiful design are there to enhance the website, not distract from its purpose.

I'll keep these as our core project requirements\:

## Filesure – CIN &amp; LLPIN Checker

(Core project objective)

**To help users understand and validate Indian company and LLP registration numbers quickly, accurately and transparently.**

### The website MUST do these things\:

1. Accept one or multiple CINs and LLPINs.
2. Identify whether each number is a CIN or LLPIN.
3. Check whether the identifier follows the correct format.
4. Explain exactly what is wrong with an invalid identifier.
5. Identify whether it represents a Company or LLP.
6. Decode the state and incorporation year from a CIN.
7. Identify listed or unlisted status from a CIN.
8. Identify company classification from a CIN.
9. Present results clearly and professionally.

### An important technical requirement

We must distinguish between\:

- **Format validation\:** Does the number follow the correct structure?
- **Official verification\:** Does the number correspond to a real registered entity, and what is its official status according to MCA records?

We need an authoritative MCA data source for the second one.

### Our design direction

# FILESURE

# Verify with confidence.

Corporate identity verification, made simple.

(Accurate) (Elegant) (Responsive)

I'll keep our original assignment requirements in mind throughout development, including the live website, GitHub repository, AI chat exports and demonstration video.

**We are building a functional corporate verification tool with a beautiful feminine identity — not just a pretty website.** 💗

## User

Send the code

## Assistant

Log in to view this content.Let's give Filesure its new identity\! 💗

We're keeping the main CIN/LLPIN verification functionality intact and changing the website's entire visual experience.

This is the new **premium pink corporate theme** with\:

- Blush pink, rose, burgundy and champagne colours.
- Elegant typography and better spacing.
- Glass-effect cards.
- Smooth animations and hover effects.
- Premium buttons and input fields.
- Responsive mobile layout.
- Beautiful verification result cards.

# Step 1 – Replace your `style.css`

Open `style.css` in VS Code, select all the old code, and paste this\:

```css

/* ==================================================
   FILESURE | PREMIUM PINK DESIGN SYSTEM
   ================================================== */

@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap');

:root {
    --pink: #E9A7C1;
    --pink-light: #FCE7F0;
    --pink-soft: #FFF0F5;
    --berry: #AD4775;
    --berry-dark: #842D55;
    --plum: #351B30;
    --plum-light: #54334D;
    --ivory: #FFF9F6;
    --white: #FFFFFF;
    --champagne: #D8B98A;
    --green: #27845E;
    --green-bg: #E8F7EF;
    --red: #C44459;
    --red-bg: #FCECEF;
    --text: #382638;
    --muted: #8A7785;
    --border: #F0DCE5;

    --shadow:
        0 12px 35px rgba(83, 36, 65, 0.08);

    --shadow-hover:
        0 18px 45px rgba(83, 36, 65, 0.15);

    --radius: 18px;
    --transition: 0.3s ease;
}

/* RESET */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 100px;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: var(--ivory);
    color: var(--text);
    line-height: 1.7;
    overflow-x: hidden;
}

button,
input,
textarea,
select {
    font-family: inherit;
}

button {
    cursor: pointer;
}

a {
    color: inherit;
    text-decoration: none;
}

/* SELECTION */

::selection {
    background: var(--pink);
    color: var(--plum);
}

/* SCROLLBAR */

::-webkit-scrollbar {
    width: 9px;
}

::-webkit-scrollbar-track {
    background: var(--pink-soft);
}

::-webkit-scrollbar-thumb {
    background: var(--pink);
    border-radius: 20px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--berry);
}

/* ==================================================
   NAVIGATION
   ================================================== */

nav,
.navbar,
header {
    position: relative;
    z-index: 100;
}

.navbar {
    position: sticky;
    top: 0;
    background: rgba(255, 249, 246, 0.92);
    backdrop-filter: blur(18px);
    border-bottom: 1px solid var(--border);
    padding: 17px 6%;
    box-shadow: 0 4px 20px rgba(53, 27, 48, 0.04);
}

.navbar a {
    font-weight: 600;
    transition: var(--transition);
}

.navbar a:hover {
    color: var(--berry);
}

.logo {
    color: var(--plum);
    font-size: 25px;
    font-weight: 800;
    letter-spacing: -1px;
}

.logo span {
    color: var(--berry);
}

/* ==================================================
   HERO SECTION
   ================================================== */

.hero {
    min-height: 570px;
    padding: 90px 8%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 50px;

    background:
        radial-gradient(
            circle at 85% 20%,
            rgba(233, 167, 193, 0.35),
            transparent 35%
        ),
        radial-gradient(
            circle at 5% 90%,
            rgba(216, 185, 138, 0.16),
            transparent 30%
        ),
        var(--ivory);
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(42px, 5vw, 68px);
    line-height: 1.13;
    color: var(--plum);
    max-width: 700px;
    letter-spacing: -1.5px;
}

.hero h1 span {
    color: var(--berry);
}

.hero p {
    color: var(--muted);
    font-size: 16px;
    max-width: 590px;
    margin-top: 22px;
    line-height: 1.9;
}

.hero > * {
    animation: fadeUp 0.8s ease both;
}

/* ==================================================
   BUTTONS
   ================================================== */

button,
.btn,
.primary-btn {
    border: none;
    border-radius: 12px;
    padding: 14px 25px;
    font-size: 14px;
    font-weight: 700;
    transition: var(--transition);
}

button,
.btn,
.primary-btn,
#checkButton {
    background: linear-gradient(
        135deg,
        var(--berry),
        var(--berry-dark)
    );
    color: white;
    box-shadow: 0 7px 18px rgba(173, 71, 117, 0.22);
}

button:hover,
.btn:hover,
.primary-btn:hover,
#checkButton:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 25px rgba(173, 71, 117, 0.3);
}

button:active {
    transform: scale(0.97);
}

#clearButton {
    background: var(--pink-light);
    color: var(--berry-dark);
    box-shadow: none;
}

#clearButton:hover {
    background: var(--pink);
}

/* ==================================================
   GENERAL SECTIONS
   ================================================== */

section {
    padding: 75px 7%;
}

section h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(28px, 4vw, 40px);
    color: var(--plum);
    margin-bottom: 18px;
}

section p {
    color: var(--muted);
}

/* ==================================================
   CARDS
   ================================================== */

.card,
.hero-card,
.feature-card,
.result-card,
.stat-card {
    background: rgba(255, 255, 255, 0.88);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 27px;
    box-shadow: var(--shadow);
    transition: var(--transition);
}

.card:hover,
.feature-card:hover,
.stat-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-hover);
    border-color: var(--pink);
}

/* ==================================================
   REGISTRATION CHECKER
   ================================================== */

.checker-section {
    background: linear-gradient(
        180deg,
        var(--pink-soft),
        var(--ivory)
    );
}

.checker-container {
    max-width: 1050px;
    margin: 35px auto;
    background: white;
    border: 1px solid var(--border);
    padding: 40px;
    border-radius: 24px;
    box-shadow: var(--shadow);
}

label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    color: var(--plum);
    margin-bottom: 10px;
}

textarea,
input {
    width: 100%;
    border: 1.5px solid var(--border);
    background: #FFFCFD;
    padding: 17px;
    border-radius: 13px;
    outline: none;
    color: var(--text);
    font-size: 15px;
    transition: var(--transition);
}

textarea {
    min-height: 160px;
    resize: vertical;
    line-height: 1.8;
}

textarea:focus,
input:focus {
    border-color: var(--berry);
    background: white;
    box-shadow: 0 0 0 4px rgba(233, 167, 193, 0.2);
}

textarea::placeholder,
input::placeholder {
    color: #B7A6B0;
}

#inputError {
    color: var(--red);
    font-size: 13px;
    font-weight: 600;
    margin-top: 10px;
}

/* ==================================================
   EXAMPLE BUTTONS
   ================================================== */

.example-btn {
    background: var(--pink-light);
    color: var(--berry-dark);
    padding: 9px 15px;
    margin: 6px 5px 6px 0;
    border: 1px solid var(--border);
    box-shadow: none;
    font-size: 12px;
}

.example-btn:hover {
    background: var(--pink);
    color: var(--plum);
}

/* ==================================================
   STATISTICS
   ================================================== */

.stats-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin: 30px 0;
}

.stat-card {
    text-align: center;
}

.stat-card h3,
.stat-card strong {
    font-size: 34px;
    color: var(--berry);
}

.stat-card p {
    font-size: 13px;
    font-weight: 600;
}

/* ==================================================
   RESULTS
   ================================================== */

#results {
    padding: 35px 7%;
}

#resultsContainer {
    display: grid;
    gap: 20px;
}

.result-card {
    animation: fadeUp 0.5s ease both;
    overflow-wrap: anywhere;
}

.result-card:hover {
    border-color: var(--pink);
}

.result-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    padding-bottom: 18px;
    border-bottom: 1px solid var(--border);
}

.result-card-header h3 {
    color: var(--plum);
    font-size: 17px;
    letter-spacing: 0.4px;
}

.result-status {
    border-radius: 30px;
    padding: 7px 14px;
    font-size: 12px;
    font-weight: 700;
}

.status-valid {
    background: var(--green-bg);
    color: var(--green);
}

.status-invalid {
    background: var(--red-bg);
    color: var(--red);
}

.result-details {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
}

.result-detail {
    background: var(--pink-soft);
    padding: 15px;
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    gap: 5px;
}

.result-detail span {
    color: var(--muted);
    font-size: 12px;
}

.result-detail strong {
    color: var(--plum);
    font-size: 14px;
    overflow-wrap: anywhere;
}

.results-disclaimer {
    background: #FFF7EB;
    border-left: 4px solid var(--champagne);
    border-radius: 8px;
    padding: 13px;
    margin-top: 20px;
    font-size: 12px;
    color: #765C3D;
}

/* ==================================================
   EMPTY RESULTS
   ================================================== */

.empty-results {
    text-align: center;
    padding: 45px 20px;
    background: white;
    border: 1px dashed var(--pink);
    border-radius: var(--radius);
}

.empty-icon {
    font-size: 45px;
    color: var(--berry);
    margin-bottom: 12px;
}

.empty-results h3 {
    color: var(--plum);
    margin-bottom: 8px;
}

.empty-results p {
    font-size: 13px;
}

/* ==================================================
   ANIMATIONS
   ================================================== */

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(25px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes float {
    0%, 100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-12px);
    }
}

@keyframes pulse {
    0%, 100% {
        box-shadow: 0 0 0 0 rgba(173, 71, 117, 0.15);
    }

    50% {
        box-shadow: 0 0 0 10px rgba(173, 71, 117, 0);
    }
}

.hero-card {
    animation: float 5s ease-in-out infinite;
}

/* ==================================================
   FOOTER
   ================================================== */

footer {
    background: var(--plum);
    color: white;
    padding: 45px 7%;
    text-align: center;
}

footer p {
    color: #E9C8D9;
    font-size: 13px;
}

footer a {
    color: var(--pink);
}

/* ==================================================
   RESPONSIVE DESIGN
   ================================================== */

@media (max-width: 768px) {

    .navbar {
        padding: 15px 5%;
    }

    .hero {
        min-height: auto;
        padding: 65px 6%;
        flex-direction: column;
        align-items: flex-start;
        gap: 30px;
    }

    .hero h1 {
        font-size: 43px;
    }

    section {
        padding: 50px 5%;
    }

    .checker-container {
        padding: 23px;
    }

    .stats-container {
        grid-template-columns: 1fr;
    }

    .result-details {
        grid-template-columns: 1fr;
    }

    .result-card {
        padding: 20px;
    }

    .result-card-header {
        align-items: flex-start;
        flex-direction: column;
    }

    button {
        max-width: 100%;
    }
}

@media (max-width: 420px) {

    .hero h1 {
        font-size: 36px;
    }

    .checker-container {
        padding: 17px;
    }

    textarea {
        font-size: 13px;
    }

}

/* ==================================================
   ACCESSIBILITY
   ================================================== */

button:focus-visible,
a:focus-visible,
input:focus-visible,
textarea:focus-visible {
    outline: 3px solid var(--champagne);
    outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {

    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }

}
```

## Step 2 – Save and refresh

1. Press `Ctrl + S`\.
2. Open your browser.
3. Press `Ctrl + R`\.
4. Look at your new colours and design.

**Important\:** This CSS preserves your existing JavaScript. It styles the known checker and result elements, but some homepage sections may need their exact HTML class names to receive the full makeover.

## Step 3 – Show me the result

Send me a screenshot after refreshing.

Then we'll work on the next upgrade: a premium dashboard, animated statistics, CSV export, search history and dark-mode toggle. We will add actual working functionality rather than just decorative buttons.

Let's make Filesure gorgeous AND technically impressive. 💗

## User

There is still soooo much fo WHITE NESS

## Assistant

GIRL, THEN WE'RE GOING MUCH BOLDER. 😭💗

I think the problem is that the previous CSS still used white cards and white backgrounds. We need to stop treating pink as an accent and make it the **main identity of Filesure**\.

My new direction: **Dark cherry pink + dusty rose + hot pink + mauve.**

## New colour direction

**Cherry Burgundy**

\#4A1735

**Hot Rose**

\#D94F91

**Dusty Pink**

\#E8A5C2

**Mauve**

\#8D4770

## Replace your existing CSS with this additional override

Don't delete your previous CSS. Paste this at the **very bottom** of `style.css`\.



```css

/* ==========================================
   FILESURE - BOLD PINK MAKEOVER
   ========================================== */

:root {
    --pink: #E8A5C2;
    --pink-light: #F7C7DC;
    --berry: #D94F91;
    --berry-dark: #A72E69;
    --plum: #4A1735;
    --plum-light: #68254E;
    --ivory: #F9E5EE;
    --white: #FFF0F6;
    --border: #E8B4CC;
    --muted: #79556C;
}

/* MAIN BACKGROUND */

html,
body {
    background: #F5D8E6 !important;
    color: #4A1735;
}

/* NAVIGATION */

.navbar {
    background: #4A1735 !important;
    border-bottom: 2px solid #D94F91;
}

.navbar a,
.navbar .logo {
    color: #FFF0F6 !important;
}

.navbar a:hover {
    color: #F7A9CB !important;
}

/* HERO */

.hero {
    background:
        radial-gradient(circle at 85% 15%,
        #EFA9C7 0%, transparent 38%),
        linear-gradient(135deg,
        #4A1735 0%,
        #71244F 55%,
        #A72E69 100%) !important;

    color: white !important;
}

.hero h1 {
    color: #FFF0F6 !important;
}

.hero h1 span {
    color: #FF9EC8 !important;
}

.hero p {
    color: #F8D9E7 !important;
}

/* ALL SECTIONS */

section,
.checker-section {
    background: #F5D8E6 !important;
}

section h2 {
    color: #4A1735 !important;
}

section p {
    color: #79556C;
}

/* CHECKER */

.checker-container {
    background: linear-gradient(
        145deg,
        #6B244D,
        #4A1735
    ) !important;

    border: 1px solid #D94F91 !important;

    box-shadow:
        0 20px 50px rgba(74, 23, 53, 0.2);
}

.checker-container label {
    color: #FFE6F0 !important;
}

.checker-container textarea,
.checker-container input {
    background: #F9E5EE !important;
    color: #4A1735 !important;
    border: 2px solid #D77AA5 !important;
}

.checker-container textarea:focus,
.checker-container input:focus {
    background: white !important;
    border-color: #FF8DBB !important;
    box-shadow: 0 0 0 4px rgba(255, 141, 187, .2);
}

/* BUTTONS */

button,
.btn,
.primary-btn,
#checkButton {
    background: linear-gradient(
        135deg,
        #F078AB,
        #D32F83
    ) !important;

    color: white !important;
    border: 1px solid #F8A9CC !important;
    box-shadow: 0 8px 22px rgba(217, 79, 145, .3);
}

button:hover {
    background: linear-gradient(
        135deg,
        #FF9BC5,
        #B52D72
    ) !important;
    transform: translateY(-4px);
}

#clearButton,
.example-btn {
    background: #F4B6D0 !important;
    color: #4A1735 !important;
}

/* STATISTICS */

.stat-card {
    background: linear-gradient(
        145deg,
        #6B244D,
        #4A1735
    ) !important;

    border: 1px solid #D94F91;
}

.stat-card h3,
.stat-card strong {
    color: #FF9FC7 !important;
}

.stat-card p {
    color: #F9D9E7 !important;
}

/* RESULTS AREA */

#results {
    background: #F5D8E6 !important;
}

.result-card {
    background: linear-gradient(
        145deg,
        #6B244D,
        #4A1735
    ) !important;

    border: 1px solid #D94F91 !important;
    box-shadow: 0 12px 30px rgba(74, 23, 53, .15);
}

.result-card-header {
    border-bottom-color: #A9577F !important;
}

.result-card-header h3 {
    color: #FFE5F0 !important;
}

.result-detail {
    background: #F2C1D7 !important;
}

.result-detail span {
    color: #75405C !important;
}

.result-detail strong {
    color: #42152F !important;
}

.results-disclaimer {
    background: #F9D7E5 !important;
    color: #54213E !important;
    border-left-color: #F078AB !important;
}

/* VALID AND INVALID */

.status-valid {
    background: #C9F1D9 !important;
    color: #17663E !important;
}

.status-invalid {
    background: #FFD0D8 !important;
    color: #A32746 !important;
}

/* EMPTY RESULTS */

.empty-results {
    background: #F0BBD2 !important;
    border: 2px dashed #AD4775 !important;
}

.empty-results h3 {
    color: #4A1735 !important;
}

/* FEATURE CARDS */

.card,
.feature-card,
.hero-card {
    background: #6B244D !important;
    border: 1px solid #D94F91 !important;
    color: #FFF0F6;
}

.card h3,
.feature-card h3,
.hero-card h3 {
    color: #FFE2EF;
}

/* FOOTER */

footer {
    background: #351126 !important;
    border-top: 3px solid #D94F91;
    color: #FFE6F0 !important;
}

footer p {
    color: #E8B4CC !important;
}

/* ANIMATION */

.card,
.feature-card,
.result-card,
.stat-card {
    transition: all .35s ease;
}

.card:hover,
.feature-card:hover,
.stat-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 18px 35px rgba(74, 23, 53, .22);
}

/* MOBILE */

@media(max-width:768px) {
    .hero {
        padding: 55px 6%;
    }

    .checker-container {
        padding: 20px;
    }
}
```



**After pasting\:**

1. Press `Ctrl + S`\.
2. Refresh your browser using `Ctrl + Shift + R` for a hard refresh.
3. Check the navigation, hero, checker and results sections.

One more thing: I want to see your updated website screenshot after this. We can then eliminate any remaining white areas by targeting the exact HTML sections rather than randomly changing colours.

Our target is a bold, feminine, premium brand — while keeping Filesure credible as a company-verification platform. 💗

## Assistant

Don't worry\! ❤️ This error is **not caused by your Filesure code**\. It means your browser is trying to open `localhost`, but the local website server (Live Server) is not running.

Let's fix it step by step.

### Step 1: Go to VS Code

1. Open your Filesure project in VS Code.
2. Open your `index.html` file.
3. Right-click anywhere inside the HTML code.
4. Click **Open with Live Server**\.



### Step 2: Check the bottom of VS Code

Look at the bottom-right corner. You should see\:

`Port: 5500`

That means Live Server is running.

### Step 3: If it still doesn't work

1. Press `Ctrl + Shift + P`\.
2. Type `Live Server: Open with Live Server`\.
3. Select that option.
4. Wait for Chrome to open your website.

**One question\:** Can you see `Go Live` or `Port: 5500` at the bottom-right corner of VS Code right now?

---

If you want, I can:

- Add JavaScript for dark mode toggle
- Optimize CSS for mobile responsiveness
- Integrate animated verification statistics
