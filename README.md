<div align="center">
  <img src="https://i.ibb.co/mFr7cn6W/Gemini-Generated-Image-64tz5264tz5264tz.png" width="900px" alt="LuminaNS-Logo" />
  <p>Advanced Notification System for JavaScript</p>
</div>


> The Enterprise-Grade, Zero-Dependency Notification System for JavaScript.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Size](https://img.shields.io/badge/size-4kb_gzipped-green.svg)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
<img alt="Ansible Collection Version" src="https://img.shields.io/ansible/collection/v/LuminaNSv2/LuminaNS">


Lumina is a highly configurable, modern notification library designed for professional web applications. It features a stack manager, promise handling, lifecycle hooks, and a beautiful glass-like UI that adapts to dark mode automatically.

## ✨ New in v2.0
- **Global Configuration:** Set defaults once, use everywhere.
- **Promise Support:** Automatically handle async loading states.
- **Pause on Hover:** Improves readability for users.
- **Smart Stacking:** Prevents screen flooding (max-toasts).
- **Positioning Engine:** Support for 5 different screen positions.

## 🚀 Quick Start

### 1. Install
Download the `src` folder and link the files.
```html
<link rel="stylesheet" href="lumina.css">
<script src="lumina.js"></script>

```

### 2. Basic Usage

```javascript
// Success
Lumina.confirmation("Your changes have been saved.", "Success");

// Error
Lumina.denied("Unable to connect to server.", "Network Error");

// Warning
Lumina.warning("Your session expires in 5 minutes.", "Session Warning");

```

---

## Advanced Configuration

You can configure Lumina globally at the start of your app:

```javascript
Lumina.config({
    position: 'bottom-right', // top-right, top-left, bottom-right, bottom-left, top-center
    duration: 5000,           // Auto-dismiss time (ms)
    maxToasts: 3,             // Max notifications visible at once
    pauseOnHover: true,       // Pause timer when mouse is over toast
    escapeDismiss: true       // Close all when ESC is pressed
});

```

---

## Promise Handling (Async)

Lumina can automatically handle loading states for your API calls.

```javascript
const myApiCall = fetch('/api/save-user');

Lumina.promise(myApiCall, {
    loading: 'Saving user data...',
    success: 'User saved successfully!',
    error: 'Failed to save user.'
});

```

*Lumina will show a spinner, wait for the promise to resolve, and then switch to a Success or Error toast automatically.*

---

## Lifecycle Hooks

Execute code at specific stages of the notification lifecycle.

```javascript
Lumina.info("System update starting...", "Update", {
    onMount: (el) => console.log("Toast appeared"),
    onClose: () => window.location.reload(), // Reload page after toast closes
    onClick: () => console.log("User clicked the toast")
});

```

---

## Theming

Lumina uses CSS Variables. Override them in your global CSS file to match your brand.

```css
:root {
    /* Brand Colors */
    --lumina-success: #00ff88;
    --lumina-error: #ff0055;
    
    /* Shape & Size */
    --lumina-radius: 4px;
    --lumina-width: 400px;
    
    /* Typography */
    --lumina-font: 'Inter', sans-serif;
}

```

## License

MIT License. Free to use for personal and commercial projects.
3.  **Advanced:** The `promise` method and `pauseOnHover` logic make this significantly more advanced than a basic script.

```
