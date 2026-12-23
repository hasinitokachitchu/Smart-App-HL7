# VaxTrack — Patient-Facing Vaccination Dashboard

- **Live App (Launch URL):** [https://hasinitokachitchu.github.io/Smart-App-HL7/launch.html](https://hasinitokachitchu.github.io/Smart-App-HL7/launch.html)
- **App Home (OAuth Redirect Target):** [https://hasinitokachitchu.github.io/Smart-App-HL7/](https://hasinitokachitchu.github.io/Smart-App-HL7/)
- **GitHub Repository:** [https://github.com/hasinitokachitchu/Smart-App-HL7](https://github.com/hasinitokachitchu/Smart-App-HL7)

---

## Launch & Testing Instructions

1. Open the launch page directly at [https://hasinitokachitchu.github.io/Smart-App-HL7/launch.html](https://hasinitokachitchu.github.io/Smart-App-HL7/launch.html).
2. You will be redirected automatically to the **SMART Health IT R4 Sandbox** patient picker.
3. Select a synthetic demo patient (for example, **Abdel Koop**) and click **Select**, then **Approve** on the consent screen.
4. Look for the **VaxTrack — Vaccination dashboard** header along with the patient's demographics card and **My Vaccination Records** table at the top of the screen—this confirms you are signed in.
5. **First actions to try:**
   - **View patient demographics:** Review the **Patient Demographics** card for the patient's full name, date of birth, calculated age, gender, phone/contact information, and address when those details are available.
   - **Filter vaccinations:** In **My Vaccination Records**, type a vaccine name into the search box or select a year from the **Year** dropdown to filter the displayed records, then click **Clear filters** to restore the full list.
   - **Browse visit history:** Open **History of Visits & Reasons** to view recorded encounters, including their dates, types or classes, and reasons when available.
   - **Browse summary tabs:** Under **Other Health Summary Details**, click between the **All**, **Conditions**, **Allergies**, **Medications**, and **Labs** tabs to inspect additional clinical records.
   - **Generate a SMART Health Link:** Scroll down to the **SMART Health Link (Share)** section and click **Create health link**. A scannable QR code and SMART Health Link (`shlink:/...`) will appear, allowing any compatible viewer to inspect the patient's International Patient Summary (IPS).

---

## 1. Working App and Clear Purpose

- **Who it helps:** Patients, parents, and caregivers managing vaccination histories across multiple clinics, pharmacies, or schools.
- **Problem it solves:** Immunization records are often scattered across different healthcare providers, making it difficult for families to verify past doses, see what may be due next, or share records during new clinic visits without filling out repetitive intake forms.
- **What I built on top of the starter app:**
  - **Authentication & Session Experience:** Added a welcome screen for signed-out users featuring the **VaxTrack** branding, the tagline *"Never Lose Track of a Dose"*, and a **Continue to secure sign-in** button, paired with a signed-in header containing a **Sign Out** option that clears browser session storage.
  - **Structured Dashboard Layout:** Organized the interface into four distinct sections: **Vaccinations & Reminders**, **History of Visits & Reasons**, **Other Health Summary Details**, and **SMART Health Link (Share)**.
  - **Patient Demographics Card:** Displays the patient's full name, date of birth, calculated age, gender, phone/contact details, and city/state address, showing **Not recorded** for any missing fields.
  - **Vaccination Records & Filtering:** Placed **My Vaccination Records** at the top of the dashboard with formatted dates (`Month Day, Year`), dose/status details, a vaccine search bar, a dynamic **Year** dropdown filter, and a **Clear filters** reset button.
  - **Upcoming Vaccinations & Reminders:** Checks for `ImmunizationRecommendation` entries and displays a clear patient safety reminder (*"Check with your healthcare provider to confirm when your next vaccination is due."*).
  - **Visit History & Clinical Summary Tabs:** Added a dedicated **History of Visits & Reasons** section powered by `Encounter` records, and organized `Condition`, `AllergyIntolerance`, `MedicationRequest`, and `Observation` resources into interactive category tabs (**All**, **Conditions**, **Allergies**, **Medications**, **Labs**) while preserving full IPS assembly and SMART Health Link QR code sharing.

---

## 2. FHIR Data Retrieval and Use

VaxTrack queries standard HL7 FHIR R4 resources for the authenticated patient using the `fhirclient` JavaScript library:

| **FHIR Resource** | **Example Request** | **How VaxTrack Uses the Response** |
| :--- | :--- | :--- |
| `Patient` | `GET /Patient/{id}` | Displays the patient's full name, date of birth, calculated age, gender, phone/contact information, and address details in the **Patient Demographics** card and populates the `Patient` entry in the IPS Bundle. |
| `Immunization` | `GET /Immunization?patient={id}` | Populates the primary **My Vaccination Records** table (Vaccine Name, formatted Date Administered, and Status/Dose), populates the dynamic **Year** filter dropdown, and adds immunization entries to the IPS Bundle. |
| `ImmunizationRecommendation` | `GET /ImmunizationRecommendation?patient={id}` | Populates **Upcoming Vaccinations & Reminders** when supported and authorized by the FHIR server, or displays a clear empty state with provider follow-up guidance. |
| `Encounter` | `GET /Encounter?patient={id}&_count=20` | Populates **History of Visits & Reasons** with the patient's available visit history, including encounter dates, types or classes, and reasons when available. |
| `Condition` | `GET /Condition?patient={id}` | Displayed in the **Conditions** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `AllergyIntolerance` | `GET /AllergyIntolerance?patient={id}` | Displayed in the **Allergies** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `MedicationRequest` | `GET /MedicationRequest?patient={id}` | Displayed in the **Medications** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `Observation` | `GET /Observation?patient={id}&category=laboratory` | Displayed in the **Labs** tab under **Other Health Summary Details** and included in the IPS Bundle. |

---

## 3. SMART Workflow and Settings

- **Launch Type:** Patient Standalone Launch (`launch.html`)
- **FHIR Server URL (`iss`):** `https://smarthealthit.org` (SMART Health IT R4 Sandbox)
- **Client ID:** Public standalone client configured in `launch.html`
- **Redirect URL:** `https://hasinitokachitchu.github.io/Smart-App-HL7/` (`index.html`)
- **Requested Scopes:** `launch/patient openid fhirUser patient/Patient.read patient/Immunization.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Observation.read`
- **Additional FHIR Requests:** The dashboard also attempts to retrieve `Encounter` and `ImmunizationRecommendation` records for the authenticated patient; availability depends on the FHIR server and permissions granted during authorization.

### How Authentication and Token Exchange Work

1. Opening `launch.html` constructs the SMART Health IT R4 Sandbox issuer URL using its patient-standalone configuration and calls `FHIR.oauth2.authorize(...)` from the `fhirclient` (SMART on FHIR JS) library.
2. `fhirclient` discovers the sandbox's authorization and token endpoints from `.well-known/smart-configuration`, generates a PKCE code verifier and challenge, and redirects the user to sign in and approve read-only scopes.
3. After approval, the sandbox redirects back to `index.html` with an authorization code. `FHIR.oauth2.ready()` exchanges that code (plus the PKCE verifier) for a short-lived access token stored in browser session storage, then attaches the bearer token automatically to every FHIR API request.

---

## 4. Accurate and Understandable Information

- **Missing values & demographics:** If a FHIR resource is missing a field (such as an administration date or dose number), VaxTrack renders a clear fallback label. Missing demographic fields (such as age, gender, phone/contact info, or address) explicitly display **Not recorded** so users can distinguish missing data from populated fields.
- **Empty sections, filters, and unsupported scopes:** When a filter returns zero matches, VaxTrack displays *"No matching vaccinations found"* with a **Clear filters** button. When the sandbox returns zero records or restricts access (such as `ImmunizationRecommendation` or `Encounter`), VaxTrack displays a clear empty or unavailable state explaining that the view reflects only what was returned for that sign-in.
- **Clinical guidance:** The **Upcoming Vaccinations & Reminders** section explicitly advises patients: *"Check with your healthcare provider to confirm when your next vaccination is due."*
- **Clear navigation:** Separating demographics, vaccinations, visit history, clinical summaries, and sharing tools into clearly labeled sections helps patients quickly locate what they need.

---

## 5. Responsible Development

- **Synthetic test data only:** All patient demographics, immunizations, and clinical records come strictly from the public SMART Health IT R4 Sandbox synthetic dataset; no real Protected Health Information (PHI) is used.
- **Read-only access:** All requested OAuth scopes are strictly `.read` scopes—VaxTrack never modifies, writes, or deletes data on the FHIR server.
- **No secrets in GitHub or recordings:** VaxTrack is a static client-side app using public standalone PKCE authentication; no API keys, passwords, or access tokens are hardcoded in the repository.
- **Session handling:** Access tokens remain strictly in temporary browser session storage, and clicking **Sign Out** clears session storage and returns the user to the welcome screen.

---

## 6. Kill the Clipboard (SMART Health Link & IPS)

VaxTrack directly supports the **Kill the Clipboard** initiative by letting patients carry and share their vaccination and health summary digitally:

1. **Retrieve & Assemble:** When the user clicks **Create health link**, VaxTrack packages their `Patient`, `Immunization`, `Condition`, `AllergyIntolerance`, `MedicationRequest`, and `Observation` records into a standardized International Patient Summary (IPS) FHIR Document Bundle.
2. **Client-Side Encryption & Upload:** Using the `jose` library with direct encryption (`dir`) and AES-GCM 256-bit encryption (`A256GCM`), the app encrypts the IPS Bundle in the browser before uploading the encrypted payload to the public SMART Health Link demo hosting service.
3. **Share via QR Code:** VaxTrack displays a SMART Health Link (`shlink:/...`) and scannable QR code containing the decryption key. Scanning the QR code in a compatible viewer retrieves and decrypts the patient's portable digital summary automatically—eliminating repetitive paper intake forms at new clinics, pharmacies, or schools.
