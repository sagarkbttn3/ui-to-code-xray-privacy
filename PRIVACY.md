# Privacy Policy for UI-to-Code X-Ray

**Effective Date:** December 13, 2026

UI-to-Code X-Ray ("the Extension") is a developer utility designed to inspect webpage elements, convert styles into Tailwind CSS, extract form schemas, and display local `fetch` network activity. Your privacy is important, and the Extension is built to operate entirely locally within your browser.

## 1. Data Collection
UI-to-Code X-Ray does **not** collect, transmit, store externally, or sell any personal data, browsing history, webpage content, form values, or network payloads.

## 2. How the Extension Processes Data Locally
All inspection features run strictly inside your browser's local memory:
- **DOM & CSS Extraction:** When you activate the scanner and click an element, the Extension reads that element's HTML structure and computed CSS locally to generate Tailwind CSS markup.
- **Form-to-Schema Extraction:** When you click a form or input element, the Extension reads field attributes (such as `name`, `id`, and `type`) locally to generate a sample JSON payload and TypeScript interface. No actual user-entered values are stored or transmitted.
- **Network Activity (Fetch Spy):** The Extension monitors outgoing `window.fetch` calls within the active page solely to display request methods, URLs, and payloads inside the local inspector panel. This data is kept only in temporary page memory and is cleared when you click "Clear Network" or reload the page.

None of this data ever leaves your device.

## 3. Permissions Used
- **`storage`:** Used exclusively to save your local on/off scanner toggle preference (`isScannerActive`) using the browser's local storage API.
- **Host Permissions (`<all_urls>`):** Required so you can activate the scanner and inspect UI components, forms, and network calls on any website you choose to visit.

## 4. Third-Party Services and Analytics
The Extension does not use third-party analytics, tracking scripts, advertising SDKs, or external APIs.

## 5. Data Sharing and Compliance
Because no user data is collected or transmitted, no data is ever shared with or sold to third parties. The Extension's handling of information adheres to the Chrome Web Store User Data Policy.

## 6. Changes to This Policy
If future updates change how the Extension handles data (for example, adding optional cloud features or paid licensing), this Privacy Policy will be updated with a new effective date before those changes take effect.

## 7. Contact
If you have any questions about this Privacy Policy, contact:
**sagarkbttn@gmail.com**
