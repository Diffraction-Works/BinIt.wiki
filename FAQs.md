# Frequently Asked Questions

## General

### What is BinIt?

BinIt is a mindful web application for thought processing. It helps you release thoughts you want to let go of, gain perspective over time, and preserve meaningful memories. Think of it as a digital ritual for mental decluttering.

### Is BinIt free?

Yes, BinIt is completely free and open source. There are no premium features or subscriptions.

### Does BinIt work offline?

Yes! Once you install BinIt as a PWA, it works fully offline. Your data never leaves your device.

---

## Privacy & Data

### Where is my data stored?

All your thoughts are stored locally on your device using IndexedDB (with localStorage as a fallback). Nothing is sent to any server.

### Can I delete all my data?

Yes. You can delete individual thoughts or clear all data through the app settings. Your data, your rules.

### Is my data backed up?

Currently, BinIt doesn't include cloud backup. If you clear your browser data, your thoughts will be lost. We recommend using the app thoughtfully and not storing extremely sensitive information.

---

## Features

### What retention periods are available?

You can choose from:
- 1 month
- 3 months
- 6 months
- 1 year

### What happens when a thought expires?

When the retention period ends, the thought moves to your **Pending Review** queue. You'll be prompted to either:
- **Burn** it — Permanently delete it with a satisfying particle effect
- **Preserve** it — Keep it forever in your Memorial section

### Can I change the retention period after submitting?

No, once a thought is submitted, the retention period is fixed. This is intentional — part of the mindful process is committing to letting go (or keeping) after reflection.

### What is the Memorial section?

The Memorial is where preserved memories live. These are thoughts you consciously chose to keep after their retention period ended. It's a collection of what truly mattered to you.

---

## Technical

### What browsers are supported?

BinIt works in all modern browsers that support Service Workers and IndexedDB:
- Chrome (desktop & mobile)
- Firefox
- Safari
- Edge

### How do I install BinIt?

On desktop: Look for the install icon in the address bar or right-click → "Install BinIt"

On mobile: Visit the site and select "Add to Home Screen" from your browser menu

### Can I use BinIt without installing?

Yes! You can use BinIt directly in your browser without installing it. However, installation is recommended for the best experience and offline access.

---

## Troubleshooting

### My thoughts aren't appearing

Try:
1. Refreshing the page
2. Checking if you're in the correct tab (Capture, Timeline, Pending, Memorial)
3. Clearing browser data and starting fresh

### The app won't install

Ensure:
1. You're using a supported browser
2. You have sufficient storage space
3. The site is loaded over HTTPS (or localhost for development)

### I found a bug

Please open an issue on GitHub with details about what happened and your browser/device info.

---

## Still Have Questions?

If your question isn't answered here, feel free to open a discussion or contribute to this wiki!
