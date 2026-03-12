# Features Documentation

This page provides detailed documentation of all BinIt features.

---

## Thought Capture

The core feature of BinIt — writing down thoughts you want to process.

### How to Use

1. Navigate to the **Capture** tab (home)
2. Type your thought in the text area (max 2000 characters)
3. Select a retention period from the dropdown
4. Click **Capture** to submit

### Tips

- Write freely — no one else will see this
- Be specific about what you want to let go of
- The retention period is permanent once set

---

## Retention Periods

Choose how long BinIt holds your thought before you review it.

### Available Options

| Period | Duration |
|--------|----------|
| 1 Month | ~30 days |
| 3 Months | ~90 days |
| 6 Months | ~180 days |
| 1 Year | ~365 days |

### How It Works

- The clock starts when you submit the thought
- You cannot change the period after submission
- When time is up, the thought moves to **Pending Review**

---

## Timeline View

A calendar visualization of when your thoughts will be ready for review.

### Access

Click the **Timeline** tab in the navigation

### Features

- Visual calendar showing all active thoughts
- Color-coded by status
- Click any date to see thoughts expiring that day
- Navigate between months with arrows

---

## Pending Review Queue

Where thoughts go when their retention period ends.

### Access

Click the **Pending** tab in the navigation

### Actions

For each pending thought, you have two choices:

1. **Burn** — Permanently delete the thought
   - Satisfying particle destruction effect
   - Gone forever, cannot be recovered

2. **Preserve** — Keep the thought as a memory
   - Moves to the Memorial section
   - Stays with you forever

---

## Memorial Section

A collection of thoughts you've chosen to preserve.

### Access

Click the **Memorial** tab in the navigation

### Features

- Gallery view of preserved memories
- Shows original thought text
- Displays when it was preserved
- Option to delete if you change your mind

---

## Crumple & Discard

A fun physics-based way to delete thoughts early (before review).

### How to Use

1. In the Capture tab, find an active thought card
2. Drag the card toward the trash icon
3. Watch it crumple as it approaches
4. Release to delete (or pull back to cancel)

### Note

This action is final — the thought is permanently deleted.

---

## Burn Effect

A satisfying visual animation when permanently deleting thoughts.

### When It Plays

- When you choose to burn a thought from Pending Review
- When you crumple & discard a thought early

### What It Shows

- Particles burst from the thought card
- Fade and disperse animation
- Accompanied by subtle sound (if enabled)

---

## Offline Support

BinIt works without an internet connection.

### How It Works

1. Service Worker caches all app assets
2. IndexedDB stores all your thoughts locally
3. Full functionality available offline
4. No data sent to any server

### Requirements

- Must install the app first (PWA)
- Initial visit must be online
- Subsequent visits work offline

---

## Data Storage

### Primary: IndexedDB

- Structured storage for thoughts
- Supports larger data than localStorage
- Better performance for complex queries

### Fallback: localStorage

- Used if IndexedDB is unavailable
- Simpler key-value storage
- Same privacy — all local

### What's Stored

- Thought text and metadata
- Creation and expiration dates
- Status (active, pending, burned, preserved)
- Timestamps for all actions

---

## Navigation Tabs

### Capture (Home)

- Write new thoughts
- View and manage active thoughts
- Crumple & discard early

### Timeline

- Calendar view of thought expiration dates
- Visual overview of your thought journey

### Pending

- Review thoughts whose retention period has ended
- Choose to burn or preserve

### Memorial

- Browse thoughts you've chosen to keep
- View your preserved memories
