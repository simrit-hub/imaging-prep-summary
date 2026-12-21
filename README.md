# Imaging Prep Summary

A patient-facing SMART on FHIR app that helps patients get ready for an imaging appointment (X-ray, CT, or MRI). After signing in, the patient sees a **"Before your scan"** box at the top of the page with the information imaging teams usually ask about: allergies, kidney function tests (creatinine and eGFR), and current medications.

Built for the HL7 Break the Code Fall 2026 credential, starting from the course's [Smart-App starter](https://github.com/samoanGuy7/Smart-App).

- **App (start here):** https://simrit-hub.github.io/imaging-prep-summary/launch.html
- **Repository:** https://github.com/simrit-hub/imaging-prep-summary

---

## Launch instructions

1. Open **https://simrit-hub.github.io/imaging-prep-summary/launch.html**
2. The app sends you to the **SMART Health IT R4 sandbox** (`launch.smarthealthit.org`) patient login page. Nothing needs to be set up or entered first. The app sets the sandbox, launch type, client ID, and scopes itself.
3. **Launch mode:** patient standalone launch.
4. In the **Patient** dropdown, choose **Mrs. Addie Tremblay** (she has a kidney test in her record, so every part of the "Before your scan" box has data). Any patient works.
5. Leave the password as it is (the sandbox accepts any password) and click **Login**.
6. On the "Authorize App Launch" screen, click **Approve**.
7. **What a successful launch shows:** the page "My imaging prep summary" with the patient's name, gender, birth date, and age, then the blue **"Before your scan"** box (Allergies, Kidney function tests, Current medications), then the full summary below it.

For Addie Tremblay you should see a line like `Estimated Glomerular Filtration Rate: 77.1 mL/min/{1.73_m2} (June 8, 2020)` under Kidney function tests, and "No allergies recorded in this record. This does not mean you have no allergies." under Allergies.

To try the optional health link, scroll down and click **Create health link**. A QR code and link appear.

To start over, click **Sign out**, then open the launch link again.

---

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who have an imaging appointment coming up.

**What problem it addresses:** before many scans, especially ones that use contrast dye, the imaging team asks patients about allergies, kidney function, and medications. Patients often do not remember this information or do not know where to find it, which leads to delays and repeated questions at the front desk. (This comes from my own experience working as an X-ray technologist.)

**What the user can do:** sign in with their own record and see, in one box at the top of the page, the three things to bring up with the imaging team. They can also see their full summary and share it with a SMART Health Link QR code.

**What I added or changed from the starter app:**
- A new **"Before your scan"** section at the top of the page (allergies, kidney function tests, current medications).
- A new FHIR search that looks only for **kidney function tests** (creatinine and eGFR, using LOINC codes) and shows the **most recent result** of each.
- Only **active** medications appear in the "Before your scan" box.
- **Honest missing-data messages.** The starter showed "None recorded" both when a list was empty and when the request failed. Now the app tells the difference (see Requirement 4).
- **Easier to read:** dates show as "March 30, 1992" instead of "1992-03-30", long decimals are rounded (77.0933 becomes 77.1), blood pressure shows both numbers, and results are sorted newest first with their dates.
- New wording throughout the page aimed at patients, plus a note that the app does not give medical advice.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/...`), which holds synthetic (fake) patients.

**FHIR resources and requests** (all in `loadSummary()` in `index.html`; `{id}` is the signed-in patient's id from the launch):

| Resource | Request | How the app uses it |
|---|---|---|
| Patient | `GET Patient/{id}` (via `client.patient.read()`) | Name, gender, birth date, and age at the top |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Allergies in "Before your scan" and the full summary, with the reaction if recorded |
| Observation (kidney) | `GET Observation?patient={id}&code=http://loinc.org\|2160-0,http://loinc.org\|33914-3,...` | Latest creatinine and eGFR result in "Before your scan" |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Active medications in "Before your scan"; all medications in the full summary |
| Condition | `GET Condition?patient={id}` | Problems list |
| Immunization | `GET Immunization?patient={id}` | Immunizations, with dates |
| Observation (all) | `GET Observation?patient={id}&_count=20` | Recent results, newest first |

**How the resources relate:** every request uses `patient={id}`, the id the sandbox gives the app after sign-in. That is how each AllergyIntolerance, MedicationRequest, and Observation is linked back to the one Patient resource, the same way an Observation's `subject.reference` points to `Patient/{id}`.

**How the app uses the responses:** each search returns a FHIR **Bundle**. The `search()` function takes the resources out of `bundle.entry`. For the kidney section, `latestPerTest()` sorts results by date and keeps only the newest result for each kind of test. `resultLine()` turns each Observation into a readable line (name, rounded value with unit, and date).

---

## Requirement 3: SMART workflow and settings

**Library:** [fhirclient.js](https://docs.smarthealthit.org/client-js/) version 3.0.1 (loaded in both HTML files).

| Component | In this app |
|---|---|
| **Launch type** | **Standalone patient launch.** The patient opens `launch.html` directly (not from inside an EHR). The FHIR server address is set in `launch.html`, and the patient context comes from the sandbox: the scope `launch/patient` asks the sandbox to let the patient pick their record during sign-in. |
| **FHIR server base URL (iss)** | The SMART Health IT R4 sandbox, built in `launch.html` as `sandboxIss` (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`). fhirclient.js reads the server's `.well-known/smart-configuration` file to find the authorization and token addresses. |
| **Client ID** | `my_web_app`. This is the app's public name tag so the server knows which app is asking. It is **not** a secret. A client secret would be a password for the app (this public browser app does not have one), and an access token is the temporary pass the app receives **after** the patient approves. |
| **Scopes** | `launch/patient` (pick a patient during sign-in), `openid fhirUser` (who signed in), and read-only scopes for `Patient`, `AllergyIntolerance`, `Condition`, `MedicationRequest`, `Immunization`, and `Observation`, limited to that one patient (`patient/...read`). Each matches data the app shows. The server or patient could grant fewer scopes than requested. If a read is not allowed, that section shows "Could not load this section." |
| **Redirect URI** | `index.html` (fhirclient turns it into `https://simrit-hub.github.io/imaging-prep-summary/index.html`). This is where the browser comes back after the patient approves. It must match what the app sent at the start, so the authorization code is only delivered to this app's page. |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html` sends the browser to the sandbox's login and approval pages. |
| **Completing authorization** | `FHIR.oauth2.ready()` at the top of the script in `index.html` handles the return. It reads the **authorization code** from the URL, exchanges it with the token endpoint for an **access token**, and returns a `client` object. Every `client.request(...)` call then sends that access token with the FHIR request. |

**The full flow:** patient opens `launch.html` → `authorize()` redirects to the sandbox → patient picks a record, logs in, and clicks Approve → sandbox redirects to `index.html` with an authorization code → `ready()` swaps the code for an access token and gets the patient id → `loadSummary()` makes the FHIR requests above using the token → `showSummary()` shows the results.

---

## Requirement 4: Accurate and understandable information

- **Missing is not the same as "none."** If a list is empty, the app says so plainly and adds that this does not mean there are none (for example, "No allergies recorded in this record. This does not mean you have no allergies.").
- **Failed is not the same as empty.** If a FHIR request fails, `search()` records the failure, and that section says "Could not load this section from the record. Try signing in again." instead of claiming nothing is there.
- **Readable values:** dates are written out ("June 8, 2020"), long decimals are rounded to one decimal place, blood pressure shows both readings, and every result shows the date it was taken so the patient can see how old it is.
- **Limits are stated on screen:** the "Before your scan" box says it only shows what is in the record and that the patient should always follow their imaging team's instructions. The sign-in page says the app does not give medical advice.

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox, which contains synthetic (fake) patients. No real patient data is used.
- **Secret protection:** the app has no client secret, passwords, or API keys in the code. The client ID is public by design. The access token is handled by fhirclient.js and kept in the browser's session storage only for the current session, so it never goes into the repository or into the submitted materials. Signing out clears it.
- **Limitations:**
  - It only shows what is in the record. It does not judge whether a scan is safe, interpret kidney results, or say which medications need to be stopped.
  - The kidney search only looks for specific LOINC codes, so results recorded under other codes would not appear.
  - "Active" medications rely on the `status` field in the record, which may be out of date.
  - The full results list shows up to 20 results, not the whole history.
  - It does not show pregnancy status, implants or devices, or past contrast reactions, which imaging teams also ask about.
  - It works with the SMART Health IT sandbox only and has not been tested with a real EHR.

## Requirement 6: "Kill the Clipboard" feature

The app keeps the starter's sharing feature, so a patient can bring their summary to an appointment instead of filling out intake forms again.

- **What it uses:** the same FHIR data the app loaded, packaged as an **International Patient Summary (IPS)** document Bundle with a Composition and sections for problems, allergies, medications, immunizations, and results.
- **How it works:** clicking **Create health link** encrypts the IPS in the browser, uploads the encrypted file to the public SMART Health Links demo server, and builds a **SMART Health Link**. The link is shown as a **QR code** and as text. The key that unlocks the file is only in the link itself, not on the server.
- **What the recipient sees:** scanning the QR code opens the summary in a SMART Health Link viewer (`viewer.tcpdev.org`).
- **How it reduces repeated data entry:** instead of rewriting allergies, medications, and history on a clipboard, the patient shows a QR code and the clinic sees the same information.
- **What works now and what is planned:** creating and scanning the link works with sandbox data. Planned: add the kidney results to their own IPS section and let the patient choose which sections to share.
