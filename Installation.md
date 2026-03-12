# Installation Guide

BinIt is a Progressive Web App (PWA) that can be installed on your device for the best experience. This guide covers installation across different platforms.

---

## Browser Requirements

BinIt requires a modern browser with the following features:
- Service Worker support
- IndexedDB support
- ES6+ JavaScript support

**Supported Browsers:**
- Chrome 70+
- Firefox 65+
- Safari 14+
- Edge 79+

---

## Desktop Installation

### Chrome / Edge

1. Open BinIt in your browser
2. Look for the **install icon** in the address bar (right side, next to the star/bookmark icon)
   - Chrome: Computer monitor icon with a downward arrow
   - Edge: Computer monitor icon
3. Click the icon
4. In the dialog, click **Install**
5. BinIt will open in its own window

**Alternative Method:**
1. Click the three-dot menu (⋮)
2. Select **More tools** → **Create shortcut**
3. Check "Open as window" if desired
4. Click **Create**

### Firefox

1. Open BinIt in Firefox
2. Click the **hamburger menu** (≡) → **Install BinIt**
3. Follow the prompts

### Safari

1. Open BinIt in Safari
2. Click the **share button** (□→)
3. Select **Add to Home Screen**
4. Enter a name and tap **Add**

---

## Mobile Installation

### Android (Chrome)

1. Open BinIt in Chrome
2. Tap the **three-dot menu**
3. Select **Add to Home Screen**
4. Confirm the name and tap **Add**

### iOS (Safari)

1. Open BinIt in Safari
2. Tap the **share button** (□→)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Done**

---

## Using Without Installation

If you prefer not to install BinIt:

1. Simply visit the URL in your browser
2. The app will function normally
3. Note: Some features like offline access require installation

---

## Offline Usage

Once installed, BinIt works fully offline:

1. The Service Worker caches all app assets
2. Your thoughts are stored in IndexedDB on your device
3. You can use BinIt without any internet connection
4. All data remains local — nothing is sent to servers

---

## Uninstalling

### Desktop

**Chrome:**
1. Right-click BinIt in your taskbar or dock
2. Select **Remove from Chrome**

**Edge:**
1. Right-click BinIt in your taskbar
2. Select **Unpin** or manually remove the shortcut

### Mobile

**Android:**
1. Long-press the BinIt icon
2. Select **Uninstall** or drag to the uninstall zone

**iOS:**
1. Long-press the BinIt icon
2. Tap **Remove Bookmark** → **Delete**

---

## Troubleshooting

### Install button not appearing

- Ensure you're using a supported browser
- Clear your browser cache and reload
- Check that you're not in incognito/private mode (for some browsers)

### App not working offline

- Reinstall the app
- Check that the Service Worker is registered (in Developer Tools → Application → Service Workers)

### Storage issues

- Free up device storage
- Delete old thoughts you no longer need
- Check browser storage limits
