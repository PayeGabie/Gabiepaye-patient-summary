# My Visit Summary

My Visit Summary is a patient-facing SMART on FHIR web app that helps a patient get ready for their next doctor's visit. Health records are often scattered across clinics, and patients end up filling out the same clipboard of problems, allergies and medicines at every visit, mostly from memory. After the patient signs in, the app puts their key health information in one place: problems, allergies, medications, immunizations and recent results (height, blood pressure, HDL and LDL). It says plainly when something is missing, or when it could not be loaded, so the patient knows what to bring up with their doctor. The patient can add their next appointment and print a clean summary to take with them. It is built for patients and caregivers, and runs against the SMART Health IT sandbox using synthetic test data only.

> Sandbox test data only. Not for medical use.

## 1. Launch the app

### Quickest way to test

**Open:** https://payegabie.github.io/Gabiepaye-patient-summary/launch/launch.html?patient=76d2fa2d-66a6-4823-8dab-52cd70822844

This link skips the patient search and goes straight to sign-in for **Mrs. Reyna Ziemann**:

1. **Patient Login** (sandbox page, authentication) for Reyna Ziemann. Sign in as her.
2. **Authorize App Launch** (sandbox page, authorization), which shows the scopes the app asks for. Approve the launch.
3. **The summary**, which lists her 10 allergies along with her problems, medications, immunizations and recent results.

The picker page accepts `?patient=<id>` only if the id contains just letters, digits and hyphens (up to 64 characters). Otherwise it ignores the link and shows the normal picker.

### Live app (GitHub Pages)

> **Note:** GitHub Pages publishes the `main` branch. The features described in this README are live there now.

The two ways below are alternatives to the quick link.

### Alternative 1: the patient picker (`launch/launch.html`)

**Start here:** https://payegabie.github.io/Gabiepaye-patient-summary/launch/launch.html

The flow is: **Browse patients → choose patient → Patient Login (authentication) → Authorize App Launch (authorization, showing the scopes) → summary**.

1. **Choose a patient (this app).** Click **Browse patients**. The SMART Patient Browser opens in a pop-up window. If nothing opens, allow pop-ups for this site and try again.
2. **Search and select a recommended patient:**
   - **Mrs. Reyna Ziemann.** Search **"Ziemann"** (born 1974-02-28). She has 10 allergy records, as well as blood pressure, HDL and LDL results. Best for seeing allergies.
   - **Bret Abdul Hayes.** Search **"Hayes"** and pick Bret Abdul Hayes. He has current and past problems, current and past medications (including some whose names come from a separate Medication record), immunizations, and blood pressure, HDL and LDL results. He has no allergy records.
3. **Submit.** Use the patient browser's submit button. The pop-up closes and sign-in starts for that patient.
4. **Patient Login (sandbox page, authentication).** The sandbox shows its login page for the patient you chose. Sign in as that patient.
5. **Authorize App Launch (sandbox page, authorization).** The sandbox shows the app and the scopes it asks for (see section 2). Approve the launch.
6. **The summary (`index.html`).** You come back to the app and see, in white cards on a sky blue page:
   - **Patient:** name, gender, birth date, age
   - **Next appointment:** entered by you (see section 6)
   - **Problems:** current and past (past is collapsed)
   - **Allergies**
   - **Medications:** current and past (past is collapsed)
   - **Immunizations:** grouped by vaccine
   - **Recent results:** height, blood pressure, HDL, LDL
   - A **Print my summary** button at the top, and **Sign out**

### Alternative 2: the sandbox's dropdown (`launch.html`)

https://payegabie.github.io/Gabiepaye-patient-summary/launch.html skips the picker:

1. You briefly see "Starting patient sign-in…".
2. The sandbox's **Patient Login** page shows a dropdown of sample patients. Choose one.
3. Approve the launch on **Authorize App Launch**. You come back to the same summary.

The patients in that dropdown are chosen by the sandbox and may vary over time. One example is **Abdul Koepp**, who has height, blood pressure, HDL and LDL results and repeated flu vaccines. To be sure of finding a specific patient, use the patient picker above.

Other pages: `index.html` opened without signing in shows a "Sign in" link. `health.html` is a simple static-hosting check.

### Run it locally

No build step and no install. From the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/launch/launch.html (patient picker) or http://localhost:8000/launch.html (dropdown) and follow the same steps. Both return to http://localhost:8000/index.html, because `redirectUri` is relative (see section 2).

## 2. SMART workflow and settings

| Setting | Value in this app | Where in the code |
| --- | --- | --- |
| SMART library | fhirclient 3.0.1 from `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js` | `<script>` tag in `launch.html` and `index.html` |
| Launch type | Patient standalone launch: the patient starts at the app, not inside an EHR | `launch.html`, `launchOptions` (first value `3`) |
| Issuer (`iss`) | The sandbox FHIR base URL (see below) | `launch.html`, `sandboxIss` |
| Client ID | `my_web_app` (public client) | `launch.html`, `FHIR.oauth2.authorize()` |
| Scopes | See the table below | `launch.html`, `FHIR.oauth2.authorize()` |
| Redirect URI | `index.html` (`launch.html`); `../index.html` (`launch/launch.html`, which sits one folder down). Both point to the same app page. | `FHIR.oauth2.authorize()` in each file |
| Start sign-in | `FHIR.oauth2.authorize()` | `launch.html` |
| Finish sign-in | `FHIR.oauth2.ready()` | `index.html`, top of the main `<script>` |

**Issuer (`iss`).** The `iss` is the FHIR server the app talks to. `launch.html` builds it as:

```
https://launch.smarthealthit.org/v/r4/sim/<launch options>/fhir
```

`<launch options>` is the `launchOptions` array turned into JSON and base64url-encoded. The sandbox reads it to know this is a patient standalone launch, so it shows its Patient Login page. If a launcher opens `launch.html?iss=...`, that `iss` is used instead (the code comment notes this).

**Client ID vs. client secret vs. access token.**
- The **client ID** (`my_web_app`) is a public name for the app. It is not secret, and it is fine for it to be in the code.
- A **client secret** is a password that a server-side ("confidential") app keeps hidden. This app runs entirely in the browser and cannot keep a secret, so it is a **public client** and has no secret. The SMART sandbox does not require one.
- An **access token** is the short-lived key the sandbox issues after the patient approves the launch. fhirclient keeps it in the browser's `sessionStorage` for this tab, sends it with each FHIR request, and it is never written into the code or the repository. **Sign out** clears `sessionStorage`.

**Scopes.** Requested in `launch.html`:

```
launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Medication.read patient/Immunization.read patient/Observation.read
```

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | In a standalone launch, asks the sandbox to let the user pick a patient and return that patient's id. The app uses this id for every request. |
| `openid` `fhirUser` | Asks for an ID token that says who signed in. This version does not display it. |
| `patient/Patient.read` | Name, gender and birth date for the Patient card. |
| `patient/Condition.read` | The Problems card. |
| `patient/AllergyIntolerance.read` | The Allergies card. |
| `patient/MedicationRequest.read` | The Medications card. |
| `patient/Medication.read` | **Added in commit `03a5c09`.** Some prescriptions do not name the medicine and only point to a separate Medication record. This scope lets the app read those records (through `_include`), so the patient sees the real name instead of "Name not available in your record". |
| `patient/Immunization.read` | The Immunizations card. |
| `patient/Observation.read` | The Recent results card (height, blood pressure, HDL, LDL). |

All scopes are read-only. The app never creates, changes or deletes FHIR data.

**Redirect URI.** After the patient approves, the sandbox sends the browser back to the redirect URI with a one-time authorization code. `FHIR.oauth2.authorize()` turns the relative `index.html` into a full URL next to `launch.html`, for example `https://payegabie.github.io/Gabiepaye-patient-summary/index.html`. The same URI is sent again when the code is exchanged for a token. If the two don't match (or, on servers that register apps, if it doesn't match the registered URI), the sign-in is refused. This stops a code from being sent to a page that isn't the app.

**`FHIR.oauth2.authorize()` (`launch.html`).** Reads the server's SMART configuration from `iss`, then redirects the browser to the sandbox's authorization page with the client ID, scopes, redirect URI and a random `state` value. fhirclient also uses PKCE when the server supports it.

**`FHIR.oauth2.ready()` (`index.html`).** Runs when the browser comes back with `?code=...&state=...`. It checks `state`, exchanges the code for an access token, and returns a client that knows the patient id (`client.patient.id`). On later visits in the same tab it restores that session. If nobody is signed in, it rejects, and the page shows the "Sign in" link instead.

## 3. FHIR resources used

Every request is a GET for the signed-in patient (`client.patient.id`). Code is in `index.html`.

| Resource | Request | Fields read | What the patient sees |
| --- | --- | --- | --- |
| Patient | `GET Patient/{id}` via `client.patient.read()` in `loadSummary()` | `name` (official first, then first), `gender`, `birthDate` | Patient card: name · gender · birth date · age. The name is also used in the print heading. |
| Condition | `GET Condition?patient={id}&_count=20`, every page, in `search()` | `code`, `clinicalStatus`, `verificationStatus`, `onsetDateTime` / `onsetPeriod.start` | Problems card, in `showProblems()`: each problem once with its most recent onset date. **Current problems** (active, recurrence, relapse) and a collapsed **Past problems** (resolved, inactive, remission). Disorders are listed first, then "Other findings and situations". |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=20`, every page | `code`, `verificationStatus` | Allergies card: one line per allergy. Records entered in error are left out (`withoutAllergiesInError()`). |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=20&_include=MedicationRequest:medication`, every page, in `searchMedicationRequests()` | `status`, `medicationCodeableConcept`, `medicationReference` (`display`, `reference`), `contained`, `authoredOn` | Medications card, in `showMedications()`: each medicine once with its last prescribed date and number of prescriptions. **Current medications** (status active) and a collapsed **Past medications** (all other statuses). |
| Medication | Returned by the `_include` above (not a separate request) | `code` | The real medicine name, when a prescription only points to a Medication record. |
| Immunization | `GET Immunization?patient={id}&_count=20`, every page | `vaccineCode`, `status`, `occurrenceDateTime` | Immunizations card: one line per vaccine with the number of doses and the most recent date, most recent first. |
| Observation | `GET Observation?patient={id}&code=<LOINC list>&_count=100`, every page, in `loadResults()` | `code`, `valueQuantity`, `component` (systolic and diastolic), `effectiveDateTime` / `effectivePeriod.start` / `issued` | Recent results card: the latest height (as "5 ft 9 in (176.4 cm)"), blood pressure ("130/86 mmHg"), HDL and LDL, each with "Measured <date>", or "Not recorded". |

**LOINC codes used for Recent results** (`CODES` in `index.html`):

| Row | Codes | Note |
| --- | --- | --- |
| Height | 8302-2 | |
| Blood pressure | panel 85354-9 or 55284-4, systolic 8480-6, diastolic 8462-4 | The sandbox stores the panel as 55284-4 and puts systolic and diastolic inside it as components. |
| HDL | 2085-9 | |
| LDL | 13457-7 or 18262-6 | The sandbox stores LDL as 18262-6 (calculated). |

## 4. Sign-in sequence (launch to first FHIR request)

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient (browser)
    participant L as launch.html
    participant FC as fhirclient 3.0.1
    participant AS as SMART sandbox (authorization)
    participant F as Sandbox FHIR server (iss)
    participant I as index.html

    P->>L: Open launch.html
    L->>FC: FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })
    FC->>F: GET {iss}/.well-known/smart-configuration
    F-->>FC: authorize and token endpoints
    FC->>AS: Redirect to authorize (client_id, scope, redirect_uri, state, aud)
    AS->>P: Patient Login page (choose a patient)
    AS->>P: Authorize App Launch page
    P->>AS: Approve
    AS->>I: Redirect to index.html?code=...&state=...
    I->>FC: FHIR.oauth2.ready()
    FC->>AS: POST token (code, client_id, redirect_uri)
    AS-->>FC: access token, patient id, granted scopes
    FC-->>I: client (client.patient.id)
    I->>F: GET Patient/{id} with Bearer access token
    F-->>I: Patient resource
```

## 5. My changes to the starter app

Eight commits on `project-1`, plus README updates.

| Commit | What changed | Why | Effect on the app |
| --- | --- | --- | --- |
| `ee71fdd` Remove health link, add recent results, show honest missing-data messages | Removed the SMART Health Link feature (QR code, encryption, upload to a demo server). Added the Recent results card. Changed the search so a failed request is no longer shown as an empty list. | Focus on visit preparation, avoid sending health data to an outside server, and never tell a patient "none" when data simply did not load. | Each section shows its items, "None recorded in your health record." or "Could not load … This does not mean there are none." |
| `15fbf31` Show all blood pressure and LDL results, height in feet, grouped immunizations | Added the sandbox's blood pressure (55284-4) and LDL (18262-6) codes. Height in feet and inches with cm. Immunizations grouped by vaccine and read from every page. | Blood pressure and LDL showed "Not recorded" even though the data existed under other codes. Repeated vaccine lines were hard to read. | Real results now appear. Height reads like "5 ft 9 in (176.4 cm)". One line per vaccine with dose count and latest date. |
| `9c0b832` Add sky blue card design, next appointment card and print view | Card layout. Next appointment card (stored only in this browser, with countdown and "Add to my calendar" .ics download). Print my summary button with print styles. | Easier to read on a phone, help the patient plan the visit, and give them something to hand to the clinic. | The patient can add an appointment, download it to their calendar and print a clean summary. |
| `84be955` Use a stronger sky blue background | Background changed to `#87CEEB`. The Sign out link was darkened to `#083358` to keep WCAG AA contrast. | A clearer design while keeping text readable. | Stronger blue page. All text on it passes AA (heading 9.5:1, link 7.4:1). |
| `ebba956` Group medications and problems into current and past, improve print page breaks | Medications and problems read from every page, de-duplicated, split into current and past (past collapsed). Disorders listed before other findings. Long cards can continue onto the next page when printed, and collapsed sections print open. | Lists were long and repetitive and mixed current with past items. | Each item shows once with its most recent date. Current items come first. Print shows everything. |
| `03a5c09` Add patient/Medication.read scope so every medication shows its name | Added `patient/Medication.read` to the scopes in `launch.html` and `launch/launch.html`. The medication search uses `_include=MedicationRequest:medication`, and falls back to a plain search if the server refuses it. | 8 of Bret Abdul Hayes's prescriptions only pointed to a Medication record, so they showed no name. | Those medicines now show their real names. "Name not available in your record" remains only as a fallback. |
| `a65f013` Write README for HL7 reviewers | Replaced the starter README with this one: launch steps, SMART settings, FHIR resources, sign-in sequence diagram, changes, data handling and checklist. | A reviewer must be able to launch and assess the app using only the README. | No change to how the app runs. Documentation only. |
| `3c365aa` Read all allergy pages, fix patient picker redirect, use HL7 checklist wording | The AllergyIntolerance search reads every page and leaves out records whose `verificationStatus` is entered-in-error (`withoutAllergiesInError()`). The patient picker `launch/launch.html` now uses `redirectUri: "../index.html"`. The README checklist uses HL7's five app requirements. | Allergies were the only section limited to the first 20 records and not filtering entered-in-error. The picker returned to `launch/index.html`, which does not exist. The checklist should match HL7's wording. | Allergies are complete and accurate. The patient picker returns to the main summary page, so reviewers can choose patients with allergies, such as Reyna Ziemann. |

## 6. Accurate and responsible data handling

- **Missing vs. failed data.** A search that worked but found nothing shows **"None recorded in your health record."** A search that failed shows **"Could not load [section]. This does not mean there are none."** The app never says "no known allergies" or "none" when data was not available. Within Recent results, a row with no value shows **"Not recorded"**. A missing date shows **"date not recorded"**.
- **No hardcoded patient id.** Every request uses `client.patient.id` from the sandbox's token response for whoever signed in.
- **Records entered in error are left out**: AllergyIntolerances and Conditions whose `verificationStatus` is `entered-in-error`, MedicationRequests with status `entered-in-error`, and Immunizations with status `entered-in-error` or `not-done` (not doses given). Nothing else is hidden. A problem with no `clinicalStatus` stays under Current problems, marked "(status not recorded)".
- **The next appointment is entered by the patient.** It is labeled "Entered by you. Not from your health record." It is stored only in this browser's `localStorage`, under a key that includes the patient id. It is never sent to the FHIR server or anywhere else. If the browser blocks storage, the appointment still shows for this visit and the app says it could not be saved. The calendar (.ics) file is created in the browser and downloaded directly.
- **Reads only.** Every scope is `.read`, and every FHIR request is a GET.
- **Synthetic data only.** The app connects only to the SMART Health IT sandbox, whose patients are synthetic test data. The printout says "Sandbox test data. Not for medical use."
- **No secrets in the repository.** The app is a public client with no client secret. Access tokens exist only in the browser session. The repository contains only static HTML, a README and notes.

## 7. Credential requirements checklist

| Requirement | Where it is met |
| --- | --- |
| **Launch and connect successfully** | Patient standalone launch against the SMART Health IT R4 sandbox with fhirclient 3.0.1. `launch.html` (and the patient picker `launch/launch.html`) builds `sandboxIss` and calls `FHIR.oauth2.authorize()` with public client `my_web_app`, read-only scopes and the redirect URI. `index.html` completes sign-in with `FHIR.oauth2.ready()`. See sections 1, 2 and 4. |
| **Retrieve relevant FHIR data** | `index.html` reads Patient, Condition, AllergyIntolerance, MedicationRequest (with the included Medication), Immunization and Observation (8 LOINC codes) for `client.patient.id`, following every page: `loadSummary()`, `search()`, `searchMedicationRequests()`, `loadResults()`. See section 3. |
| **Do something with that data** | Removes duplicate problems and medicines and splits them into current and past (`showProblems()`, `showMedications()`). Groups immunizations by vaccine (`groupImmunizations()`). Picks the latest height, blood pressure (from panel components), HDL and LDL, and shows height in feet and inches (`showResults()`, `renderBloodPressure()`, `formatHeight()`). Adds a patient-entered next appointment with a countdown and calendar file, and a printable summary. |
| **Include a change to the starter app** | Eight commits on `project-1`, plus README updates, listed in section 5: removed the SMART Health Link, added Recent results, honest missing-data messages, the card design, appointment and print, current and past grouping, `patient/Medication.read` with `_include`, complete allergy reading, the patient picker redirect fix, and this README. |
| **Present information accurately** | "None recorded in your health record." vs. "Could not load … This does not mean there are none." (`search()`, `fillList()`, `showResultsError()`). "Not recorded" and "date not recorded" for missing values. Entered-in-error records are left out. The appointment is labeled "Entered by you. Not from your health record." Synthetic data only, with a "Not for medical use" notice. WCAG AA contrast. See section 6. |
| Sharing (IPS / SMART Health Link / QR code) | **Not applicable: removed in this version** (commit `ee71fdd`) |

## 8. Known limitations and what I learned

### Known limitations

- **Live site:** GitHub Pages serves the `main` branch, so the live site shows only what has been merged into `main`. A change appears there a few minutes after it is merged (see section 1).
- **Recent results:** covers four measures only. A result recorded under a LOINC code the app doesn't list will show as "Not recorded".
- **Problems ordering:** problems are listed "disorders first" based only on whether their text ends in "(disorder)". Some conditions recorded without that label go under "Other findings and situations" instead. For Reyna Ziemann, for example, this includes Hypertension and Prediabetes. Nothing is hidden; only the order and subheading are affected.
- **Height:** converted to feet and inches only when the server sends centimeters. Other units are shown as sent.
- **Next appointment:**
  - It is saved only in the browser where it was entered. It does not follow the patient to another device.
  - Signing out does not delete it.
  - The calendar file uses the device's local time.
- **Printing:** page breaks depend on the browser.
- **Sandbox only:** the app is not connected to any real EHR.

### What I learned

Building this app taught me that SMART permissions decide what a patient sees. Eight of Bret's medicines showed no name until I added the `patient/Medication.read` scope, which made scopes feel real to me, not just settings.
