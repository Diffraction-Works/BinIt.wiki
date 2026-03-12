# Welcome to BinIt Wiki

**BinIt** is a mindful single-page web application designed for *thought processing* — a digital ritual for releasing or preserving thoughts.

> *"Release • Reflect • Remember"*

---

## What is BinIt?

BinIt is a privacy-first web app that helps you let go of intrusive thoughts, process mental clutter, and preserve meaningful memories. Unlike traditional journaling, BinIt adds a temporal dimension: thoughts have an expiration date, after which you consciously decide whether to burn them or keep them forever.

### The Core Philosophy

We often hold onto thoughts that no longer serve us. BinIt provides a structured way to:

- **Release** — Write down thoughts you want to let go of
- **Reflect** — Let time pass and gain perspective
- **Remember** — Choose what truly matters to keep

---

## Features

| Feature | Description |
|---------|-------------|
| **Thought Capture** | Write thoughts up to 2000 characters with a clean, focused interface |
| **Retention Periods** | Choose hold duration: 1 month, 3 months, 6 months, or 1 year |
| **Crumple & Discard** | Drag thoughts to a virtual trash can with realistic crumpling physics |
| **Calendar/Timeline** | Visual calendar showing when thoughts are due for review |
| **Pending Review** | Queue of thoughts awaiting your decision after retention expires |
| **Memorial Section** | Preserved memories that you've chosen to keep forever |
| **Burn Effect** | Satisfying particle animations when permanently deleting thoughts |
| **Offline Support** | Works without internet via Service Worker |

---

## Getting Started

### Using BinIt

1. **Capture a Thought** — Write whatever is on your mind in the input area
2. **Set Retention Period** — Choose how long you want to hold the thought
3. **Wait** — Let time pass and gain perspective
4. **Review** — When the retention period ends, decide to burn or preserve
5. **Repeat** — Build your ritual of mindful thought processing

### Installation

BinIt is a Progressive Web App (PWA) that works in any modern browser:

- **Online**: Visit the hosted version and click "Install" or add to home screen
- **Offline**: Once installed, works completely offline
- **Data Storage**: All data is stored locally on your device (IndexedDB/localStorage)

---

## How It Works

### Thought Lifecycle

```
ACTIVE → PENDING_REVIEW → (BURNED | PRESERVED)
```

| Status | Description |
|--------|-------------|
| **ACTIVE** | Thought is being held, waiting for retention period to end |
| **PENDING_REVIEW** | Retention period has ended, awaiting your decision |
| **BURNED** | Permanently deleted with a satisfying burn effect |
| **PRESERVED** | Moved to Memorial, kept forever as a cherished memory |

### Data Model

Each thought contains:

- `id` — Unique identifier
- `text` — The thought content (up to 2000 characters)
- `createdAt` — When the thought was written
- `destructionDate` — When the retention period ends
- `retentionPeriod` — Chosen hold duration
- `status` — Current state (ACTIVE, PENDING_REVIEW, BURNED, PRESERVED)
- `burnedAt` / `preservedAt` — Timestamps for final action

---

## Technology

BinIt is built with simplicity and privacy in mind:

- **Vanilla JavaScript** — No frameworks, just pure web APIs
- **CSS3** — Glass-morphism design with fluid animations
- **IndexedDB** — Primary storage (with localStorage fallback)
- **Service Worker** — Enables full offline functionality
- **PWA** — Installable as a native app

### Privacy

- **All data stays on your device** — No cloud sync, no accounts
- **No tracking** — No analytics or external requests
- **You control your data** — Delete anything anytime

---

## Contributing

Interested in improving BinIt? Here's how you can help:

1. **Report bugs** — Open an issue with details
2. **Suggest features** — Share your ideas
3. **Contribute code** — Submit pull requests
4. **Improve docs** — Help make this wiki better

---

## Related Pages

- [Installation Guide](installation.md) — Detailed setup instructions
- [Features Documentation](features.md) — Deep dive into each feature
- [FAQ](faq.md) — Frequently asked questions
- [Changelog](../CHANGELOG.md) — Version history

---

*BinIt — Mindful thought processing for a clearer mind.*
