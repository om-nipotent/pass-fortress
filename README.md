# 🛡️ PassFortress — Password Strength Analyzer & Generator

**Enterprise-grade password strength analysis and cryptographically-secure password generation — zero dependencies, fully client-side.**

![Version](https://img.shields.io/badge/version-2.0.0-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)
![NIST Aware](https://img.shields.io/badge/NIST-SP%20800--63B-purple?style=flat-square)
![WCAG](https://img.shields.io/badge/WCAG-Accessible-orange?style=flat-square)

---

## ✨ Features

### 🔍 Password Strength Detector
- **Real-time scoring** — 0-100 strength score with visual feedback (Very Weak → Very Strong)
- **Dual entropy metrics** — both Shannon entropy and pool-based entropy calculations
- **Crack time estimation** — online (100 attempts/sec) and offline (10B attempts/sec) scenarios
- **11-rule checklist** — length tiers (8/12/16), character types, repetition, patterns, dictionary words, and character diversity
- **L33tspeak detection** — normalizes substitutions like `p@$$w0rd` → `password`
- **Keyboard pattern detection** — catches sequences like `qwerty`, `asdfgh`, and reverse variants
- **Sequential character detection** — flags runs like `abcd`, `1234`, and descending sequences
- **Date pattern detection** — identifies embedded years (19xx, 20xx) and date formats
- **Common password blocklist** — 500+ known breached/common passwords
- **Dictionary substring matching** — catches embedded dictionary words ≥ 5 characters
- **Character composition bar** — visual breakdown of uppercase, lowercase, digits, and symbols

### ⚡ Password Generator
- **Two generation modes:**
  - **Random** — configurable length (8–64 chars) with character type toggles
  - **Passphrase** — Diceware-style using a curated 2,048-word EFF wordlist (11 bits/word)
- **Cryptographically secure** — uses `crypto.getRandomValues()` with rejection sampling for unbiased output
- **Fisher-Yates shuffle** — guarantees uniform distribution of characters
- **Character type guarantees** — at least one character from each enabled category
- **Exclude ambiguous characters** — optional removal of `0`, `O`, `l`, `1`, `I`
- **Passphrase customization:**
  - Word count (3–8 words)
  - Capitalize words
  - Add random number / symbol at random positions
  - Configurable separator (dash, dot, underscore, space)
- **Entropy warning** — alerts when generated password falls below 60 bits
- **Session history** — last 5 generated passwords (stored masked, never in plaintext)
- **Auto-clear** — passwords are wiped from memory after 5 minutes

### 🎨 Design & UX
- **Dark/Light mode** — system-preference aware with manual toggle, persisted to `localStorage`
- **Glassmorphism UI** — frosted glass cards with subtle gradients and glow effects
- **Micro-animations** — shimmer bars, pulse glows, shake feedback, scale transitions
- **Fully responsive** — adapts from desktop (1140px) down to mobile (480px)
- **Color-coded output** — generated passwords are syntax-highlighted by character type
- **Toast notifications** — non-intrusive feedback for copy/clear actions

### ♿ Accessibility
- **WCAG compliant** — semantic HTML, ARIA labels, roles, and live regions
- **Keyboard navigable** — all interactive elements are focusable with visible focus states
- **Screen reader support** — `aria-live` regions announce strength changes
- **Reduced motion** — respects `prefers-reduced-motion` media query

### 🔒 Security
- **Zero network requests** — everything runs 100% client-side (CSP enforced: `connect-src 'none'`)
- **No external dependencies** — single self-contained HTML file
- **No plaintext storage** — history only stores masked passwords
- **Memory hygiene** — clear button and 5-minute auto-wipe
- **Unbiased CSPRNG** — rejection sampling eliminates modulo bias

---

## 🚀 Getting Started

### Quick Start

1. Download or clone the repository
2. Open `password-tool.html` in any modern browser
3. That's it — no build step, no server, no dependencies

```bash
# Clone the repo
git clone <your-repo-url>
cd password-tool

# Open directly
open password-tool.html        # macOS
xdg-open password-tool.html    # Linux
start password-tool.html       # Windows
```

### Requirements

- Any modern browser with JavaScript enabled (Chrome, Firefox, Safari, Edge)
- Web Crypto API support (all modern browsers)

---

## 📖 Usage

### Analyzing a Password

1. Type or paste a password into the **Strength Detector** input
2. Review the real-time score, entropy metrics, and crack time estimates
3. Check the rules checklist — green ✓ = pass, red ✗ = penalty, gray — = miss
4. Examine the character composition bar for balance

### Generating a Password

1. Choose a mode: **Random** or **Passphrase**
2. Adjust length/word count and toggle character options
3. Click **Generate** — the password appears color-coded
4. Click **Copy** to copy to clipboard
5. Click **Clear** to wipe the password from memory

---

## 🏗️ Architecture

```
password-tool.html (single file — 1,618 lines)
├── <head>
│   ├── Meta / SEO / CSP headers
│   ├── Google Fonts (Inter, JetBrains Mono)
│   └── <style> — Full design system with CSS custom properties
│       ├── Design tokens (dark + light themes)
│       ├── Glass card components
│       ├── Strength bar & segments
│       ├── Generator panel & controls
│       ├── Toggle switches & range sliders
│       └── Responsive breakpoints & reduced motion
├── <body>
│   ├── Header (logo, theme toggle, version badge)
│   ├── Main Grid (2-column → 1-column responsive)
│   │   ├── Detector Panel (input, strength bar, stats, rules, composition)
│   │   └── Generator Panel (modes, output, controls, history)
│   ├── Tips Panel (collapsible security best practices)
│   └── Toast notification
└── <script> — Core logic (IIFE, strict mode)
    ├── EFF Diceware wordlist (2,048 words)
    ├── Common password blocklist (500+)
    ├── Dictionary word set
    ├── Keyboard pattern list
    ├── L33tspeak mapping
    ├── CSPRNG with rejection sampling
    ├── Dual entropy calculations
    ├── Scoring engine v2 (rules + penalties + hard caps)
    ├── Password generator (random + passphrase)
    ├── Fisher-Yates shuffle
    ├── UI rendering & event listeners
    └── Theme management
```

---

## 🧮 Scoring Algorithm

The scoring engine uses a **points-based system** (0–100) with bonuses and penalties:

| Category | Criteria | Points |
|---|---|---|
| **Length** | ≥ 8 chars | +10 |
| | ≥ 12 chars | +10 |
| | ≥ 16 chars | +10 |
| | ≥ 20 chars | +10 |
| **Character Types** | Uppercase (A-Z) | +10 |
| | Lowercase (a-z) | +10 |
| | Digits (0-9) | +10 |
| | Symbols (!@#$…) | +15 |
| **Entropy** | Pool entropy > 60 bits | +5 |
| | Pool entropy > 80 bits | +5 |
| **Blocklist** | Not a common/dictionary password | +5 |
| **Penalties** | Repeated chars (aaa) | −10 |
| | Keyboard/sequential patterns | −20 |
| | Date patterns (2024, 01/01/25) | −5 |
| | Low character diversity (< 40% unique) | −15 |
| **Hard Cap** | Common password detected | max 5 |

### Strength Levels

| Score | Level | Color |
|---|---|---|
| 0–20 | Very Weak | 🔴 Red |
| 21–40 | Weak | 🟠 Orange |
| 41–60 | Fair | 🟡 Yellow |
| 61–80 | Strong | 🔵 Blue |
| 81–100 | Very Strong | 🟢 Green |

---

## 🔐 Security Considerations

| Concern | Mitigation |
|---|---|
| Network exfiltration | CSP `connect-src: 'none'` — no outbound requests |
| Password leakage to history | History stores only masked passwords (first/last 2 chars visible) |
| Clipboard persistence | User is responsible; Clear button wipes internal state |
| Modulo bias in RNG | Rejection sampling on `Uint32Array` values |
| L33tspeak bypass | Normalization layer decodes common substitutions |
| Session persistence | Passwords auto-clear after 5 minutes; nothing is saved to disk |

---

## 📚 References & Standards

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — Digital Identity Guidelines: Authentication & Lifecycle Management
- [EFF Diceware Wordlist](https://www.eff.org/dice) — Passphrase generation standard
- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues) — Cryptographic random number generation
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/) — Web Content Accessibility Guidelines

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 (semantic) |
| Styling | Vanilla CSS (custom properties, glassmorphism, responsive) |
| Logic | Vanilla JavaScript (ES2020+, strict mode, IIFE) |
| Typography | Inter + JetBrains Mono (Google Fonts) |
| RNG | Web Crypto API (`crypto.getRandomValues`) |
| Dependencies | **None** |

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute.

---

<p align="center">
  Built with 🔒 security-first principles — no tracking, no analytics, no network calls.
</p>
