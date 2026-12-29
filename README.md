# SmartFace Attendance — prototype

A Vite + React attendance prototype using face-api.js in the browser.

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open the local URL shown by Vite.
5. Click **Load AI models**, then **Start camera**. Allow camera permission.
6. Register a consenting test user, then choose IN or OUT and scan.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: Vite.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy. Use HTTPS; camera access requires a secure context.

## Important limitations
- This is a learning/demo prototype, not a production attendance system.
- Face descriptors and attendance logs are stored in browser localStorage. They are not encrypted, not shared across devices, and can be cleared by the browser.
- The AI model weights are downloaded from a public CDN at runtime, so internet access is required.
- Browser-side face matching is not secure identity verification. It does not include reliable liveness/anti-spoofing, server-side authorization, audit controls, or protected biometric storage.
- Do not enroll anyone without informed consent. Do not use this prototype for payroll, discipline, or real employee decisions.
- A production version needs a secure backend, access controls, encrypted biometric templates, retention/deletion policy, manual alternative, and legal/privacy review.
