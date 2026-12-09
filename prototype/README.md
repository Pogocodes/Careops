# CareOps - Quarantine Centre Operations Prototype

A static, browser-based operational workflow prototype for the FactWise Technical Product Management assessment. It includes 74 fictional active patients and fictional historical outcome records.

## Run locally
1. Open `index.html` in a current Chrome, Edge or Firefox browser. No build step, package installation or server is required.
2. Select a demo persona in the top-right role selector. Role changes are simulated and are not security controls.
3. Use the patient directory, temperature log, doctor rounds, discharge queue, outcomes and rules screens to explore the workflow.
4. Choose **Head Doctor** and use **Reset demo** to restore the original scenario. Reset removes all CareOps demo changes from this browser's local storage.

The app persists its demo state in `localStorage` for this browser profile. Clearing site data or using another browser/device produces a separate workspace.

## Deploy on Vercel
1. Put the contents of the `prototype` folder (`index.html`, `README.md` and `vercel.json`) in a Git repository.
2. Import that repository in Vercel.
3. Select **Other** / static site if prompted. Leave the build command empty and use `.` as the output directory.
4. Deploy. The included `vercel.json` enables clean URLs; no build or paid API is required.

## Deploy on Netlify
1. Sign in to Netlify and choose **Add new site** -> **Deploy manually** (or open Netlify Drop).
2. Drag the `prototype` folder, containing `index.html`, into the deployment area.
3. Open the generated URL and verify the main workflows. No build command is needed.

## Product rules represented
- Maximum of 74 active patients and unique patient IDs; active beds cannot be shared.
- One official temperature per active patient per centre-local calendar date. Duplicate entries are blocked. Corrections append the corrected value, reason, actor and timestamp without replacing the original.
- A doctor visit requires that day's temperature, and only one completed visit per patient per day is accepted.
- A fever-free streak requires readings below the configured demo threshold for three consecutive completed local calendar dates before today. Fever or a missing date breaks the streak. This is an operational interpretation only; the Head Doctor must confirm what “three full days” means for the centre.
- A doctor recommendation is required before discharge. A bed is released only after an administrator closes the episode. Deceased outcome confirmation is a separate clinical action and also requires administrative closure before bed release.
- Mortality and recovery use deceased / (recovered + deceased) and recovered / (recovered + deceased). Transferred, active and unresolved records are excluded. The reporting period and numerator/denominator are displayed; the small demo cohort is not statistically conclusive.

## Limitations and clinical safety
- This is a front-end demonstration, not a production clinical system. **localStorage persistence and role switching are demo-only, not production security.** There is no authentication, server-side authorization, shared database, encryption-at-rest, or production audit retention.
- The seeded 38.0°C threshold is a demonstration value, not a medically approved threshold. A Head Doctor must configure and clinically approve the real policy.
- Three daily observations do not prove continuous absence of fever over 72 hours. The operational definition and discharge policy need explicit clinical governance approval.
- Production use requires secure identity and access management, server-side validation, transactional storage, encrypted transport and storage, immutable audit retention, backups, monitoring, privacy review and clinical governance.
