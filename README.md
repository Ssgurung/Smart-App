# My Health Record

My Health Record is a patient-facing app for my Break the Code Fall 2026 credential. It brings recent measurements and a health summary together on one page. Patients can review a synthetic record and choose to share an encrypted copy with someone they trust.

- **Application** — [https://ssgurung.github.io/Smart-App/launch.html](https://ssgurung.github.io/Smart-App/launch.html)
- **Repository** — [https://github.com/ssgurung/Smart-App](https://github.com/ssgurung/Smart-App)

## Launch instructions

| Setting | Value |
| --- | --- |
| Start here | `https://ssgurung.github.io/Smart-App/launch.html` |
| Environment | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) |
| Launch type | Patient standalone |
| Public configuration | Included in [launch.html](launch.html). No client secret or manual setup is needed for this demo. |
| Return page | `https://ssgurung.github.io/Smart-App/index.html` |

1. Open the [application](https://ssgurung.github.io/Smart-App/launch.html) in a browser. It redirects you to the sandbox.
2. Choose a synthetic patient. For a first demonstration, try **Addie Tremblay** if available. Follow the simulated patient login prompts.
3. Review the requested access and approve it if prompted. The browser returns to **My health record**.
4. Check the name, gender, birth date and age. Review **Recent results**, then **Health summary**. Use **Show more** to expand longer lists. What you see depends on the selected record.
5. To demonstrate sharing, wait for **Your summary is ready to share.** Select **Create health link** and confirm only if the record contains sample data. This uploads an encrypted copy to a public demonstration service.
6. Copy the entire link into another browser window or scan the QR code and open the address. Follow the viewer prompts to read the shared summary. Keep the link and QR code private.
7. Select **Sign out** to clear the local session and remove the displayed link and QR code. This does not revoke a shared link.

**Troubleshooting**

- If the site does not load, open the [health check](https://ssgurung.github.io/Smart-App/health.html). It checks static hosting only.
- If sign-in fails, restart from `launch.html`. If a section fails, reload the record or sign in again. A different synthetic patient can help distinguish a record-specific issue from a wider outage.
- If sharing stays disabled, check the section messages and use the configured course sandbox. Recent results can still appear after the full test search fails. If the QR code fails to display, use the complete link if available.

## Requirement 1: Working app and clear purpose

Patients often need to look up information in several places before an appointment. Here they can check recent measurements, review conditions, allergies, medications, immunizations and other tests, then share a single summary.

I extended the starter sign-in and summary workflow with a patient details panel, a responsive four-row results view, blood pressure pairing, expandable lists and separate messages for missing and unavailable information. I also added checks that keep sharing disabled when a clinical search fails.

## Requirement 2: FHIR data retrieval and use

In [index.html](index.html), `start()` gets the authorized patient ID from `client.patient.id`. It calls `client.patient.read()` and checks that the returned Patient has that ID before showing the record. In the requests below, `{id}` stands for that ID. Paths are relative to the authorized FHIR server.

| Resource | GET request | How the app uses it |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | `patientName()` checks available names. The page shows gender and birth date, and `age()` calculates age from a complete birth date. |
| Observation | `GET Observation?patient={id}&_count=50` | Supplies recent measurements, additional tests and the summary document. |
| Condition | `GET Condition?patient={id}&_count=100` | Shows health conditions with available status and date. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=100` | Lists recorded allergies and intolerances. |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=100` | `medicine()` finds a name in the order, a contained medication or the reference display. An order alone does not prove current use. |
| Immunization | `GET Immunization?patient={id}&_count=100` | Shows vaccine names, dates and status, including “Not given” when applicable. |

### How the app checks the record

`search()` uses `client.request()` and checks that each page is a FHIR search Bundle. The `_count` parameter requests a page size. The app follows `next` links within the server base and rejects repeated pages. It checks `subject.reference` on observations, conditions and medication requests, and `patient.reference` on allergies and immunizations. Relative and same-server absolute references can include a version suffix. A missing or mismatched patient reference fails the search.

`loadSummary()` coordinates five searches. `loadSection()` and `clinicalLine()` turn the results into readable lists. Recent results and the summary share one Observation search. If it fails, `loadResults()` retries for recent measurements only with the following request (shown decoded).

```http
GET Observation?patient={id}&_count=50&code=8302-2,85354-9,55284-4,8480-6,8462-4,2085-9,13457-7
```

That retry cannot complete the summary or enable sharing.

### How measurements are selected

- `measurement()` checks coded measurements. For height (`8302-2`), HDL (`2085-9`) and LDL (`13457-7`), the app selects the newest result using `effectiveDateTime`, falling back to `issued`.
- `showPressure()` prefers the newest complete blood pressure panel. It recognizes LOINC `85354-9`, the older grouping `55284-4` and locally named panels with both recognized components. It looks for one systolic (`8480-6`) and one diastolic (`8462-4`) value with compatible units. Some sandbox records may still show “Not recorded” if the app cannot recognize the panel or pair its components.
- If no complete panel is available, separate measurements must have the same measurement time and an unambiguous pair. A shared date or release time alone is insufficient.

## Requirement 3: SMART workflow and settings

Both pages load the SMART JavaScript client **`fhirclient` 3.0.1**. The browser and sandbox handle sign-in without an application backend.

| Component | Implementation |
| --- | --- |
| 1. Launch type | Patient standalone. `launchOptions` starts with `3`. The patient starts at the app and selects a record in the sandbox. |
| 2. FHIR base URL and discovery | `launch.html` builds `iss` as `https://launch.smarthealthit.org/v/r4/sim/{encodedOptions}/fhir` using the URL-safe Base64 encoding of the launch options. The SDK discovers authorization and token endpoints using `.well-known/smart-configuration` or the FHIR CapabilityStatement at `metadata`. |
| 3. Client ID | `my_web_app` identifies the public app. A client secret is a private credential that a browser app cannot keep confidential. This app has none. An access token is issued after authorization and gives the client limited access to the record. |
| 4. Scopes | The nine requests below describe the access the app asks for. The server can grant fewer permissions or deny access. |
| 5. Redirect URI | `index.html` resolves to `https://ssgurung.github.io/Smart-App/index.html` on this GitHub Pages site. |
| 6. `FHIR.oauth2.authorize()` | Starts the authorization request in `launch.html` and redirects the browser to the sandbox. |
| 7. `FHIR.oauth2.ready()` | In `index.html`, the SDK completes the authorization code exchange or resumes an existing session and returns the FHIR client. |

| Requested scope | Purpose |
| --- | --- |
| `launch/patient` | Ask the sandbox to establish which patient the app can access. |
| `openid` | Request OpenID Connect sign-in identity. |
| `fhirUser` | Request a FHIR identity reference for the signed-in user. The app uses patient context to choose the record. |
| `patient/Patient.read` | Read patient details. |
| `patient/Observation.read` | Read measurements and tests. |
| `patient/Condition.read` | Read recorded conditions. |
| `patient/AllergyIntolerance.read` | Read allergies and intolerances. |
| `patient/MedicationRequest.read` | Read medication orders. |
| `patient/Immunization.read` | Read vaccination records. |

After approval, the browser returns with a short-lived authorization code. During `FHIR.oauth2.ready()`, the SDK exchanges that code for an access token and receives the patient context. The SDK sends the token with `client.patient.read()` to read the selected patient’s record and with `client.request()` to search for that patient’s clinical information. The server limits access to the permissions it granted.

**PKCE** (Proof Key for Code Exchange) ties the code exchange to the browser that started it. The app leaves `pkceMode` unset. In [SDK version 3.0.1](https://github.com/smart-on-fhir/client-js/blob/v3.0.1/src/smart.ts), the default uses a challenge when discovery advertises `S256`. In that case the SDK sends a challenge during authorization and the matching verifier during the token exchange. Whether a particular launch used PKCE requires checking that session.

## Requirement 4: Accurate and understandable information

The page puts patient details first, followed by measurements with dates and units, then the health summary. It adapts to phone screens. Each summary list initially shows up to four items.

`displayNumber()` normally shows height, HDL and LDL to one decimal place and blood pressure as whole numbers. It preserves comparison signs and avoids rounding a nonzero value to zero or changing a comparison limit. Other tests retain more precision. Display formatting leaves the original values in the shared document unchanged.

| Message | What it means |
| --- | --- |
| “Not recorded” | A usable value or blood pressure pair is missing. |
| “This sandbox patient has no matching observations.” | The search returned no recognized recent measurements. Other tests may still appear. |
| “No information recorded.” | A completed search found no items to display. This does **not** establish that the patient has no conditions or allergies. |
| “We couldn’t load this information. Please try again later.” | The section failed to load. Other sections can remain visible, but sharing stays disabled. |

The app asks for confirmation before uploading and disables the button while it creates a link. Patients can cancel before the upload begins.

## Requirement 5: Responsible development

- **Use synthetic data only.** The app checks the course server and patient ID before enabling sharing. The person sharing must also confirm the record contains only sample data.
- **Keep FHIR access read-only.** The app reads the record without creating or updating FHIR resources. Sharing uses a separate demonstration service.
- **Protect credentials.** Keep access tokens, authorization codes, passwords, encryption keys and generated links out of source code, screenshots and public submissions. The FHIR access token is not sent to the sharing host. That service issues its own upload credential.
- **Sign out after the demonstration.** `endSession()` clears browser session storage and the visible sharing details. This educational prototype has not been assessed for production use or HIPAA compliance.

## Requirement 6: Kill the Clipboard feature

A patient could share a summary before a visit so the recipient can review the information without asking the patient to copy the same medication, allergy and vaccination lists onto another form. The recipient still needs to verify the information.

1. **Retrieve.** The app reads the selected Patient and the five clinical resource types. It waits for all summary searches to succeed before enabling sharing.
2. **Assemble.** After confirmation, `ipsBundle()` builds an International Patient Summary (IPS)-style FHIR R4 document Bundle. The first entry is a Composition that organizes five sections. The Patient and clinical entries have local UUID addresses. References point to those entries. `clinicalCopy()` selects fields for the document, which includes older results as well as recent ones.
3. **Encrypt.** `encryptSummary()` uses the browser’s Web Crypto API to generate a random 256-bit key and encrypt the document with AES-GCM. This also lets the viewer detect changes to the encrypted content. The result is packaged as compact JSON Web Encryption (JWE).
4. **Upload.** `uploadEncrypted()` requests an empty link from `https://api.vaxx.link/api/shl`, then uses the service’s upload credential to send the encrypted file. The upload contains no plaintext clinical document or decryption key.
5. **Create the link and QR code.** `createHealthLink()` puts the service address and key into a SMART Health Link in the viewer URL fragment, after the `#`. `drawQr()` uses QRCode.js in the browser to encode the same viewer address.
6. **Open the summary.** The recipient opens the full link or scans the QR code. The [demonstration viewer](https://viewer.tcpdev.org/shlink.html) uses the link to request the encrypted content and decrypt it in the recipient’s browser.

### From sign-in to sharing

```mermaid
sequenceDiagram
    actor P as Patient
    participant A as App in browser
    participant S as SMART sandbox
    participant F as FHIR R4 server
    participant H as Demo sharing host
    participant V as Recipient viewer
    P->>A: Open launch.html
    A->>F: Discover SMART endpoints
    F-->>A: Authorization and token endpoints
    A->>S: Redirect for authorization
    P->>S: Select patient, sign in and approve
    S-->>A: Redirect to index.html with code
    A->>S: Exchange code with verifier if PKCE applies
    S-->>A: Access token and patient context
    A->>F: Read Patient, then search five clinical types
    F-->>A: Patient and search pages
    A-->>P: Display record and section status
    opt Complete course summary and confirmed sharing
        P->>A: Create health link and confirm sample data
        A->>A: Build and encrypt document
        A->>H: Request empty link
        H-->>A: Link ID and upload credential
        A->>H: Upload encrypted file
        H-->>A: Confirm upload
        A-->>P: Display link and QR code
        P->>V: Share link or QR code with recipient
        V->>H: Request shared content
        H-->>V: Return encrypted content
        V->>V: Decrypt and display summary
    end
```

## Known limitations

- Observation retrieval remains unresolved for some sandbox patients. Recent measurements may load while the broader Test results section fails.
- Some additional test results still display excessive decimal places.
- Full IPS standards conformance has not been validated.
- The viewer displays the summary without directly importing it into a provider’s electronic health record (EHR).
- The public sharing service is for demonstration only. Never upload real patient information.
- **Anyone with the link or QR code may be able to read the shared summary, even after sign-out.**

## Files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Configures the public client and starts sign-in. |
| [index.html](index.html) | Handles the return from sign-in, reads and displays the record, builds the document and manages sharing and sign-out. |
| [health.html](health.html) | Checks whether GitHub Pages can serve a static page. |
| [.nojekyll](.nojekyll) | Tells GitHub Pages to skip Jekyll processing. |
| [README.md](README.md) | Explains the launch, implementation, credential requirements and limitations. |

## References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch and authorization](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [SMART Health IT sandbox and launcher](https://launch.smarthealthit.org/)
- [SMART JavaScript FHIR client documentation](https://docs.smarthealthit.org/client-js/)
- [HL7 International Patient Summary implementation guide](https://hl7.org/fhir/uv/ips/)
- [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
