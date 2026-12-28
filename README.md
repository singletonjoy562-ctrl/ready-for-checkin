# Ready For Check-In

A patient-facing SMART on FHIR app. Patients see what their health record already says before a visit, choose what to share, and give it to the front desk with a QR code instead of filling out a clipboard.

- **Open the app:** https://singletonjoy562-ctrl.github.io/ready-for-checkin/launch.html
- **Source code:** https://github.com/singletonjoy562-ctrl/ready-for-checkin
- **Built from:** the Break the Code [Smart-App starter](https://github.com/samoanGuy7/Smart-App), with help from AI tools

## Launch instructions

No setup, account or launcher settings are needed. The app connects to the public SMART Health IT R4 sandbox using a **patient standalone launch**.

1. Open https://singletonjoy562-ctrl.github.io/ready-for-checkin/launch.html. The sandbox's **Patient Login** page opens.
2. Choose **Mr. Bret Abdul Hayes**. If he isn't listed, choose any patient. The sandbox is shared, so its test records can change.
3. Leave the password as it is and click **Login**, then **Approve**.
4. **A successful launch** shows "Ready For Check-In" with the patient's name, followed by health conditions, allergies and medicines.
5. **Try this:** scroll to "Share with the front desk" and click **Create my QR code**. Scan the code, or paste the link below it into a new tab, to see what the front desk would see.

## Requirement 1: Working app and clear purpose

**Who it's for:** patients getting ready for a clinic visit.

**Problem:** patients rewrite the same conditions, medicines and allergies on paper at each visit, often from memory, even though much of it is already in an electronic record.

**What I changed from the starter app:**
- The starter already included the patient summary and QR code. I added the choice of what to share.
- Reworded the page as the questions a clinic asks at check-in.
- Request every page of results. The starter stopped at 20 records per type, which hid active medicines.
- Show each medicine once, with active ones first and the date it was last prescribed.
- Show each condition once, and separate health conditions from personal details such as employment or housing.
- Show only the newest of six key results, with dates.
- Let the patient choose which sections to share. Personal details are off by default.
- Share only the patient's name, birth date and sex, not their address or ID numbers.
- Tell the difference between "nothing is listed" and "we couldn't load this."

## Requirement 2: FHIR data retrieval and use

The app reads from the SMART Health IT R4 sandbox. `{id}` is the patient ID received at sign-in. Using it in every request connects each resource to the right patient.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, sex, birth date and age |
| Condition | `GET Condition?patient={id}&_count=100` | Health conditions, and a separate list of personal details |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=100` | Allergies |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=100` | Medicines, grouped by name |
| Immunization | `GET Immunization?patient={id}&_count=100` | Vaccines received |
| Observation | `GET Observation?patient={id}&_count=100` | Newest blood pressure, weight, height, A1c, HDL and LDL, found by LOINC code (`85354-9`, `29463-7`, `8302-2`, `4548-4`, `2085-9`, `18262-6`) |

The `search()` function in `index.html` makes these requests and follows the "next" links until every page is loaded.

## Requirement 3: SMART workflow and settings

| Setting | Value |
| --- | --- |
| Launch type | Standalone patient launch. The patient opens the app directly, and `launch/patient` asks the sandbox to say which patient signed in. |
| FHIR server (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/.../fhir`. The middle part holds the sandbox's launch settings and is built in `launch.html`. |
| Client ID | `my_web_app`. This is a public name for the app, not a password. |
| Client secret | None. Browser code can't keep a secret. |
| Redirect URI | `https://singletonjoy562-ctrl.github.io/ready-for-checkin/index.html` |
| Library | `fhirclient` 3.0.1 |

**Scopes**

| Scope | Why it's needed |
| --- | --- |
| `launch/patient` | Tells the app which patient signed in |
| `openid fhirUser` | Identifies the signed-in user. The app doesn't display this. |
| `patient/Patient.read` | Name, birth date and sex |
| `patient/Condition.read` | Health conditions |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medicines |
| `patient/Immunization.read` | Vaccines |
| `patient/Observation.read` | Recent results |

A server can grant fewer scopes than the app asks for. The scopes actually granted appear under **How this app got your data** at the bottom of the page.

**What happens at sign-in**

1. `launch.html` calls `FHIR.oauth2.authorize()`. The library finds the server's sign-in addresses from its SMART configuration and sends the browser there.
2. The patient signs in and approves the scopes.
3. The sandbox sends the browser back to the redirect URI with a one-time authorization code.
4. `index.html` calls `FHIR.oauth2.ready()`, which exchanges the code for an access token. The library uses PKCE, which proves the app finishing sign-in is the one that started it.
5. The library attaches the access token to each FHIR request.

## Requirement 4: Accurate and understandable information

- **Nothing returned:** "Nothing is listed in this record. That doesn't mean you have none, so tell the front desk if you do."
- **Request failed:** "We couldn't load this. Reload the page, or tell the front desk."
- **Missing details** appear as "date not recorded," "not recorded" or "Name not recorded."
- "Active" is only what the record says. The patient still needs to confirm what they take.
- The page tells patients that the record may be incomplete or out of date and isn't medical advice.

## Requirement 5: Responsible development

- **Synthetic data:** every patient comes from the public sandbox and is made up. Don't enter real health information.
- **Secret protection:** the app has no client secret. The access token stays in the browser tab's session storage, is cleared at sign-out, and is never displayed or saved in this repository.
- **Read-only:** the app can't change the patient's FHIR record.

**Limitations**

- It reads from one sandbox, so records from other health systems won't appear.
- Patients can't correct or add information in the app.
- Health conditions are identified by names ending in "(disorder)." Some medical history, such as "History of myocardial infarction (situation)," appears under "Other findings and personal details" instead.
- Medicines and conditions are grouped by exact name, so the same medicine at two strengths appears twice. Vaccines aren't grouped, so yearly flu shots repeat.
- The shared summary includes each active prescription, so a medicine can appear more than once in the viewer.
- The conditions list doesn't show whether a condition is current or resolved.
- Some medicine records don't include a name.
- The shared summary follows the layout of an International Patient Summary, but it hasn't been formally validated.

## Requirement 6: Kill the Clipboard feature

**What it shares:** the sections the patient ticks, plus their name, birth date and sex.

**How it works:**

1. The app builds a patient summary in the browser, based on the International Patient Summary (IPS).
2. It encrypts the summary in the browser and stores only the encrypted file on a public SMART Health Links demo server.
3. The QR code contains a SMART Health Link with the file's location and the key to open it.
4. The front desk scans the code and reads the summary in a web viewer.

**How it reduces repeated data entry:** the patient doesn't have to rewrite information that's already in their record, and the front desk receives it in a standard format.

**Works now:** choosing sections, creating the QR code and opening the summary in a viewer.

**Planned:** patient notes and corrections, links that expire, a passcode, and importing into a clinic's EHR. For now, anyone with the code can open the summary.
