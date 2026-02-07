# LinkShield - Technical Design Document

## 1. System Architecture
LinkShield follows a layered modular architecture designed for high performance and mobile native integration.

```mermaid
graph TD
    UI[React Interface] --> Controllers[App Hooks / State]
    Controllers --> Detector[Phishing Detector Service]
    Detector --> Heuristics[Heuristic Engine]
    Detector --> Content[Content Analysis Service]
    Detector --> AI[Gemini AI Service]
    Content --> Proxy[Secure Proxy Layer]
    Proxy --> WWW[External Internet]
    UI --> Native[Capacitor Native Plugins]
    Native --> Scanner[MLKit Barcode Scanner]
```

## 2. Core Components

### 2.1 Heuristic Engine (`phishingDetector.ts`)
- **Typosquatting Detection**: Uses Levenshtein distance to compare input domains against a database of ~100 trusted global brands.
- **Pattern Matching**: RegEx-based detection for punycode, IP addresses, and high-risk TLDs (.zip, .mov, etc.).
- **Scoring Engine**: Weights multiple flags to produce a base risk score.

### 2.2 Content Analysis Service (`contentAnalysisService.ts`)
- **Headless Rendering**: Simulates a browser environment to see the final rendered HTML.
- **Visual Inspection**: Scans for "Login Form" patterns on non-matching domains.
- **Proxy Tunneling**: Uses `CapacitorHttp` or external proxies to bypass CORS and hide user metadata.

### 2.3 AI Intelligence (`geminiService.ts`)
- **Site Intent Analysis**: Sends stripped metadata to Google Gemini to determine if a site is "Brand Impersonation" or "Malicious Intent".
- **Zero-Day Logic**: Detects threats that aren't yet on global blacklists.

## 3. Data Flow
1. **Input**: User scans QR or pastes URL.
2. **Phase 1 (Pre-Filter)**: Immediate check against blocked domains and trusted allowlists.
3. **Phase 2 (Static Analysis)**: Heuristic scoring of the URL string.
4. **Phase 3 (Active Analysis)**: Content fetching through proxy and form detection.
5. **Phase 4 (AI Verdict)**: Final consensus reached by the risk scoring algorithm.
6. **Output**: Result card displayed with "Safe", "Suspicious", or "Malicious" status.

## 4. Security Philosophy
- **Isolation**: Suspicious links are never opened in the system browser until verified.
- **Anonymity**: The application acts as a middleman, ensuring the attacker never interacts directly with the user's browser during the analysis phase.
- **Transparency**: Every detection reason is explained to the user to build security awareness.
