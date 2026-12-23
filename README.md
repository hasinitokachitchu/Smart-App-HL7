# VaxTrack — Patient-Facing Vaccination Dashboard

* **Live App (Launch URL):**  [github.io](https://hasinitokachitchu.github.io/Smart-App-HL7/launch.html)
* **App Home (OAuth Redirect Target):** https://hasinitokachitchu.github.io/Smart-App-HL7/ 
* **GitHub Repository:**  [github.com](https://github.com/hasinitokachitchu/Smart-App-HL7)
---

## Launch & Testing Instructions

1. Open the launch page directly at your GitHub Pages `launch.html` URL.
2. You will be redirected automatically to the **SMART Health IT R4 Sandbox** patient picker.
3. Select a synthetic demo patient (for example, **Abdel Koop**) and click **Select**, then **Approve** on the consent screen.
4. Look for the **VaxTrack — Vaccination dashboard** header along with the patient's name, date of birth, and **My Vaccination Records** table at the top of the screen—this confirms you are signed in.
5. **First actions to try:**
   * **Filter vaccinations:** In **My Vaccination Records**, type a vaccine name into the search box or select a year from the **Year** dropdown to filter the displayed records, then click **Clear filters** to restore the full list.
   * **Browse summary tabs:** Under **Other Health Summary Details**, click between the **All**, **Conditions**, **Allergies**, **Medications**, and **Labs** tabs to inspect additional clinical records.
   * **Generate a SMART Health Link:** Scroll down to the **SMART Health Link** section and click **Create health link**. A scannable QR code and SMART Health Link (`shlink:/...`) will appear, allowing any compatible viewer to inspect the patient's International Patient Summary (IPS).

---

## 1. Working App and Clear Purpose

* **Who it helps:** Patients, parents, and caregivers managing vaccination histories across multiple clinics, pharmacies, or schools.
* **Problem it solves:** Immunization records are often scattered across different healthcare providers, making it difficult for families to verify past doses, see what may be due next, or share records during new clinic visits without filling out repetitive intake forms.
* **What I built on top of the starter app:**
  * Rebranded and redesigned the interface into **VaxTrack**, placing the patient's name, date of birth, and **My Vaccination Records** table at the top of the dashboard with formatted dates (`Month Day, Year`) and dose/status details.
  * Added an interactive vaccine search bar and dynamic **Year** filter (populated from the patient's immunization dates) with a **Clear filters** reset button that filters the table without altering the underlying summary bundle.
  * Added an **Upcoming Vaccinations & Reminders** section that checks for `ImmunizationRecommendation` entries and displays a clear patient safety reminder (*"Check with your healthcare provider to confirm when your next vaccination is due."*).
  * Organized `Condition`, `AllergyIntolerance`, `MedicationRequest`, and `Observation` resources into interactive category tabs (**All**, **Conditions**, **Allergies**, **Medications**, **Labs**) under **Other Health Summary Details** while preserving full International Patient Summary (IPS) assembly and SMART Health Link QR code sharing.

---

## 2. FHIR Data Retrieval and Use

VaxTrack queries standard HL7 FHIR R4 resources for the authenticated patient using the `fhirclient` JavaScript library:

| FHIR Resource | Example Request | How VaxTrack Uses the Response |
| :--- | :--- | :--- |
| `Patient` | `GET /Patient/{id}` | Displays the patient's full name and date of birth at the top of the dashboard and populates the `Patient` entry in the IPS Bundle. |
| `Immunization` | `GET /Immunization?patient={id}` | Populates the primary **My Vaccination Records** table (Vaccine Name, formatted Date Administered, and Status/Dose), populates the dynamic **Year** filter dropdown, and adds immunization entries to the IPS Bundle. |
| `ImmunizationRecommendation` | `GET /ImmunizationRecommendation?patient={id}` | Populates **Upcoming Vaccinations & Reminders** when supported and authorized by the FHIR server, or displays a clear empty state with provider follow-up guidance. |
| `Condition` | `GET /Condition?patient={id}` | Displayed in the **Conditions** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `AllergyIntolerance` | `GET /AllergyIntolerance?patient={id}` | Displayed in the **Allergies** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `MedicationRequest` | `GET /MedicationRequest?patient={id}` | Displayed in the **Medications** tab under **Other Health Summary Details** and included in the IPS Bundle. |
| `Observation` | `GET /Observation?patient={id}&category=laboratory` | Displayed in the **Labs** tab under **Other Health Summary Details** and included in the IPS Bundle. |

---

## 3. SMART Workflow and Settings

* **Launch Type:** Patient Standalone Launch (`launch.html`)
* **FHIR Server URL (`iss`):** `https://smarthealthit.org` (SMART Health IT R4 Sandbox)
* **Client ID:** Public standalone client configured in `launch.html`
* **Redirect URL:** Your GitHub Pages `index.html` URL
* **Scopes:** `launch/patient openid fhirUser patient/Patient.read patient/Immunization.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Observation.read`

### How Authentication and Token Exchange Work

1. Opening `launch.html` calls `FHIR.oauth2.authorize(...)` from the `fhirclient` (SMART on FHIR JS) library.
2. `fhirclient` discovers the sandbox's authorization and token endpoints from `.well-known/smart-configuration`, generates a PKCE code verifier and challenge, and redirects the user to sign in and approve read-only scopes.
3. After approval, the sandbox redirects back to `index.html` with an authorization code. `FHIR.oauth2.ready()` exchanges that code (plus the PKCE verifier) for a short-lived access token stored in browser session storage, then attaches the bearer token automatically to every FHIR API request.

---

## 4. Accurate and Understandable Information

* **Missing values:** If an individual FHIR resource is missing a field (such as an administration date or dose number), VaxTrack renders a clear fallback label rather than blank or broken text.
* **Empty sections, filters, and unsupported scopes:** When a filter returns zero matches, VaxTrack displays *"No matching vaccinations found"* with a **Clear filters** button. When the sandbox returns zero records for a clinical category (or does not authorize `ImmunizationRecommendation`), VaxTrack explicitly indicates that no records were returned by the server so patients understand the view reflects only what is available in that sandbox record.
* **Clinical guidance:** The **Upcoming Vaccinations & Reminders** section explicitly advises patients: *"Check with your healthcare provider to confirm when your next vaccination is due."*

---

## 5. Responsible Development

* **Synthetic test data only:** All patient demographics, immunizations, and clinical records come strictly from the public SMART Health IT R4 Sandbox synthetic dataset; no real Protected Health Information (PHI) is used.
* **Read-only access:** All requested OAuth scopes are strictly `.read` scopes—VaxTrack never modifies, writes, or deletes data on the FHIR server.
* **No secrets in GitHub or recordings:** VaxTrack is a static client-side app using public standalone PKCE authentication; no API keys, passwords, or access tokens are hardcoded in the repository, and session tokens remain strictly in temporary browser session storage.

---

## 6. Kill the Clipboard (SMART Health Link & IPS)

VaxTrack directly supports the **Kill the Clipboard** initiative by letting patients carry and share their vaccination and health summary digitally:

1. **Retrieve & Assemble:** When the user clicks **Create health link**, VaxTrack packages their `Patient`, `Immunization`, `Condition`, `AllergyIntolerance`, `MedicationRequest`, and `Observation` records into a standardized International Patient Summary (IPS) FHIR Document Bundle.
2. **Encrypt & Upload:** The app encrypts the IPS Bundle client-side and uploads the encrypted payload to the public SMART Health Link demo hosting service.
3. **Share via QR Code:** VaxTrack displays a SMART Health Link (`shlink:/...`) and QR code containing the decryption key. Scanning the QR code in a compatible viewer retrieves and decrypts the patient's summary automatically—eliminating repetitive paper intake forms at new clinics, pharmacies, or schools.
