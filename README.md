# OfferTrust — Transparent & Verified Recruitment Offer Portal

**Built for CODEX MONARCH COMMUNITY PromptWars 2026 (Hack2Skill)**

OfferTrust is a multi-role recruitment offer verification, consent-based compensation sharing, and governance platform designed to eliminate fake offer letters, prevent dual-offer discrepancies, and bring transparency to campus placements and lateral hiring.

---

## Key Features

### 1. Candidate Portal
- **Verified Offer Vault:** View cryptographically anchored offers (`OT-2026-XXXX`) with full CTC breakdown (Fixed, Variable, Joining Bonus), issuer trust score, and verification status.
- **Single-Acceptance Conflict Protection:** Prevents accepting multiple conflicting offers simultaneously while tracking status across `Offered`, `Accepted`, `Declined`, `Withdrawn`, and `Joined`.
- **AI-OCR Offer & Document Classifier:** Extracts compensation fields from uploaded offer documents, validates X.509 digital signatures, detects font-overlay tampering, and rejects non-offer uploads (such as resumes/CVs or transcripts).
- **Consent & Privacy Control Center:** Granular privacy controls allowing candidates to approve or deny HR verification requests before any competing offer or compensation data is shared.
- **Side-by-Side Offer Comparison:** Compare verified offers across Fixed Pay, Variable Pay, Total CTC, and location.

### 2. HR & Company Portal
- **Official Offer Issuance:** Issue SHA-256 signed verified offers directly into a candidate's vault using their Candidate ID.
- **Consent-Gated Competing Offer Check:** Query a candidate's ID to check existing offer status and verified CTC—strictly locked behind explicit candidate consent.
- **Candidate-Submitted Letter Verification:** Verify external offer letters against issuer records and digital hash registries.

### 3. Placement Cell & Trust Admin Governance
- **Zero-PII Transparency Dashboard:** Aggregated market benchmarks and verified CTC insights by role and company tier without exposing private candidate data.
- **Evidence-Backed Blacklist & Appeals Registry:** Report fraudulent offers or bad actors with verified evidence, review appeals, and log decisions in an immutable digital audit trail.

---

## Tech Stack
- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)
- **Architecture:** Single-file client-side state engine with role-based access switching (`Candidate`, `HR & Company`, `Placement Admin`), binary/text document inspection, and simulated SHA-256 cryptographic anchoring.

---

## Quick Demo Guide (For Judges)
1. **Switch Roles:** Use the top navigation bar switcher to toggle between **Candidate (`Aarav Sharma`)**, **HR (`TechNova Systems`)**, and **Admin (`Placement Cell`)**.
2. **Test Document Verification & Rejection:** In the Candidate Portal scanner, use the one-click test presets (**Authentic Offer**, **Tampered / Fake**, or **Wrong Doc (CV)**) or upload a local file to test AI-OCR extraction and document classification.
3. **Test Consent-Gated HR Check:** In the HR Portal, query `CAND-2026-0419` to see zero-trust blocking, switch to Candidate to approve `REQ-501`, and re-check in HR to unlock verified compensation details.
4. **Issue a Live Offer:** Mint a new offer in the HR Portal for `CAND-2026-0419` and view it immediately in the Candidate Vault.

---

## Repository Structure
```text
├── index.html   # Complete OfferTrust web application (Candidate, HR, and Admin portals)
└── README.md    # Project overview and evaluation guide
