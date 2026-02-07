# LinkShield - Project Requirements

## 1. Overview
LinkShield is a mobile-first security application designed to protect users from phishing URLs and QR code threats ("Quishing"). It provides real-time analysis using a multi-layered defense system.

## 2. Functional Requirements

### 2.1 Core Detection Features
- **URL Analysis**: Manually input and analyze any URL for phishing signatures.
- **Native QR Scanning**: Integrated camera scanner to detect and intercept malicious links in QR codes.
- **Heuristic Scoring**: Algorithm-based detection of typosquatting, suspicious TLDs, and IP-based domains.
- **AI-Powered Analysis**: Integration with Google Gemini (LLM) to verify site intent and branding authenticity.
- **Deep Content Inspection**: Headless rendering of pages to detect hidden phishing forms and deceptive UI layouts.

### 2.2 User Experience
- **Real-Time Results**: Fast analysis with a clear risk score (0-100).
- **Scan History**: Locally stored history of previous scans for quick reference.
- **Allowlist Management**: Ability for users to trust specific domains and bypass future alerts.
- **Direct Reporting**: One-tap access to report confirmed phishing sites to official cybercrime portals.

### 2.3 Security & Privacy
- **Secure Proxy Tunnel**: All web analysis must be routed through a proxy to hide the user's IP and device fingerprint from attackers.
- **Native Interception**: Intercept suspicious link clicks before they are executed by the system browser.

## 3. Technical Requirements

### 3.1 Platform
- **Mobile First**: Support for Android and iOS using Capacitor.
- **Web Fallback**: Functionality available in standard browsers (excluding native camera features).

### 3.2 Stack
- **Frontend**: React (v18+) with TypeScript.
- **Mobile Framework**: Capacitor (v7+).
- **AI Integration**: Google Generative AI (Gemini SDK).
- **Analysis Backend**: Node.js/Vite environment with support for headless parsing.

## 4. Non-Functional Requirements
- **Performance**: Analysis should complete within 5-10 seconds.
- **Accuracy**: Minimize false positives for trusted domains (Google, Microsoft, etc.) while catching zero-day threats.
- **Privacy**: No user-identifying data should be sent to external scanners.
