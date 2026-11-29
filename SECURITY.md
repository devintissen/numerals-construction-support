# Security Policy

## Supported Versions

Security updates are provided for the latest stable release of Numerals.

| Version | Supported |
| ------- | --------- |
| Latest Release | ✅ Yes |
| Older Releases | ❌ No |
| Development Builds | ❌ No |

## Reporting a Vulnerability

If you discover a security vulnerability in Numerals, please report it privately by email to [numeralssupport@gmail.com](mailto:numeralssupport@gmail.com), with "Security" in the subject line.

### What to Include

- Steps to reproduce the vulnerability
- Potential impact
- A proof of concept (if applicable)
- Your environment (operating system, application version, and where you got Numerals)

Please **do not disclose security vulnerabilities publicly** until they have been reviewed and addressed.

## What to Expect

After a report is submitted:

- We will acknowledge receipt as soon as reasonably possible.
- We will investigate the report.
- If the issue is confirmed, we will work on a fix and coordinate responsible disclosure.
- Once a fix is available, it is delivered as an update through the Mac App Store and the Microsoft Store.

## Scope

This policy applies to:

- The Numerals desktop application
- Official releases published by the project

Third-party libraries and dependencies maintain their own security policies and disclosure processes.

## How Numerals Protects You

Numerals is a calculator, so it is built to do nothing else. It never goes
online, never runs anything you type as code, and never reads or writes files
outside its own settings.

**Offline by design**
- Every network request is cancelled before it leaves the machine, whether it
  comes from a page or from the app itself. Numerals has no telemetry, no
  analytics and no update check that phones home.
- The routes around that request filter are closed too: no host name is ever
  resolved (so no DNS query is sent, not even for DNS prefetching), and WebRTC
  gets no UDP or direct TCP connections.
- Pages may only load the app's own files, served from a private `app://`
  address. The app's own code (`main.js`, `preload.js`, `package.json`) and
  anything else on disk can't be reached from a page.

**Nothing typed can become code**
- Calculations and formulas are worked out by a small parser that only knows
  numbers, variable names and `+ − × ÷ ( ) %`. Nothing is ever passed to
  `eval` or run as script.
- Pages are built with DOM methods and `textContent` only. Trusted Types is
  enforced, so the browser itself refuses any attempt to write HTML or script
  from a string, even if a future bug tried to.
- A strict Content Security Policy allows only the app's own scripts, styles,
  images and fonts: no inline script, no `eval`, no plugins, no frames.
- Variable names JavaScript treats specially (`__proto__`, `constructor`,
  `prototype`) are refused, and typed values live in objects without a
  prototype.

**Locked-down windows**
- Every page runs in Chromium's sandbox with context isolation and no Node.js
  access. The only bridge to the rest of the app is a handful of functions,
  each checked again in the main process: copy a plain number, open the
  formula editor, show the formula menu, and report the theme.
- Messages are accepted only from the top frame of the app's own pages.
- Pages can't open windows, navigate away, embed other pages or web views,
  download files, or use the camera, microphone, location, clipboard,
  USB, serial, HID or Bluetooth devices. Every permission is denied.
- Cut, Copy and Paste in the app's own text-box menu run only right after a
  real click or key press, so page code alone can never read the clipboard
  or put arbitrary text on it.
- Released builds can't open DevTools and refuse to start with switches that
  would let another program debug them, run its own code as one of the app's
  helper processes, turn off the sandbox, site isolation or web security, or
  undo the offline lock.
  Electron fuses turn off running as Node.js, `NODE_OPTIONS` and `--inspect`,
  and check the app archive's integrity before loading it.
- No compiled-code cache is kept in the user's data folder, which any program
  could write to; scripts run only from the integrity-checked app archive.

**The operating system enforces it too**
- The Mac App Store build runs in Apple's App Sandbox with no extra
  entitlements: macOS itself blocks network access and any file outside the
  app's own container.
- The Microsoft Store package declares no network capability, only the
  `runFullTrust` capability every Electron app needs. Windows doesn't limit a
  full-trust app's network access by capability, though, so on Windows the
  offline lock above is what keeps Numerals offline.
- Both stores deliver updates themselves, so Numerals has no updater and no
  update server.

**Small supply chain**
- The released app contains no third-party runtime packages: only Electron
  and Numerals' own code. Build tools are pinned in
  `package-lock.json`, checked by `npm audit` in CI and kept current by
  Dependabot.

**Your data stays yours**
- History, formulas and the theme choice are stored locally on your device
  and nowhere else. Everything read back from storage is checked again, so a
  damaged or hand-edited file can't break or take over the app.

## Security Best Practices

Users should:

- Download Numerals only from the Mac App Store, the Microsoft Store or its official Windows setup.
- Keep the application up to date.
- Avoid running modified or untrusted builds.
- Report suspected security issues responsibly.

## Disclosure Policy

We appreciate responsible disclosure and ask that security researchers give us reasonable time to investigate and resolve reported issues before publicly discussing them.

Thank you for helping keep Numerals secure.
