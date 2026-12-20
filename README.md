# Avefold Task: Profile Card

A responsive profile card built as a single HTML page. Manual test cases for the card are documented in [TEST-CASES.md](TEST-CASES.md).

## Files

```
avefold-task/
├── index.html       # Profile card page
├── TEST-CASES.md    # Manual test cases and results
├── screenshots/     # Page and Codex screenshots
└── README.md
```

## Getting Started

1. Clone or download the repository.
2. Open `index.html` in a browser.

No build step or dependencies are required.

## Features

- Profile content display
- Light and dark themes
- Responsive layout for different screen sizes
- Keyboard navigation
- Accessibility support (visible focus states, reduced motion)
- Save Contact: downloads a vCard (`.vcf`) file and shows a visible confirmation message

## Screenshots

| Desktop, light | Desktop, dark |
|---|---|
| ![Profile card on desktop in light theme](screenshots/desktop-light.png) | ![Profile card on desktop in dark theme](screenshots/desktop-dark.png) |

| Mobile, light | Mobile, dark |
|---|---|
| <img src="screenshots/mobile-light.png" alt="Profile card on mobile in light theme" width="280"> | <img src="screenshots/mobile-dark.png" alt="Profile card on mobile in dark theme" width="280"> |

## Built with Codex

The page was generated and improved with OpenAI Codex in VS Code. The screenshot shows the first prompt, Codex's reply and the system date and time.

![Codex prompt and reply, 20 December 2026, 6:20 AM](screenshots/codex-prompt-1.png)

## Testing

The card was tested manually against 18 test cases, covering content, themes, layout, keyboard, accessibility, motion, save contact, resilience, and console output. Full details are in [TEST-CASES.md](TEST-CASES.md).

- **Browser tested:** Chrome (version not recorded)
- **Result:** 18 / 18 test cases passed

### Not yet tested

- Other browsers
- Physical mobile devices
- Screen reader compatibility

## Author

Ahsan Adil ([@m-ahsanadil](https://github.com/m-ahsanadil))
