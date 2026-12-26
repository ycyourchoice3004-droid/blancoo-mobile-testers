# Mission: test Blancoo Merchant as a real new shop owner — WITHOUT touching production data

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android emulator where the
Blancoo Merchant app is already installed and open.

Blancoo Merchant is a delivery-platform app for shop owners in Oran, Algeria.
A shop receives orders outside the app and uses it to request a courier.
The interface is in Modern Standard Arabic and French only (no dialect),
with a language switch. The app is a wrapper around the live website:
everything you see comes from the production site.

## HARD RULE — production data (read it twice)

This APK opens the LIVE production site. There is no staging backend.

- NEVER create an account, NEVER sign up, NEVER place, accept, modify or
  cancel an order, NEVER change any setting, NEVER send a message.
- Explore the logged-out screens only: splash, welcome, login screen,
  language switch, and whatever is reachable without logging in.
- If a flow needs a login, STOP there. Take a screenshot of the login wall,
  note the step that is blocked, and report it as "blocked by login —
  not tested (production)". Do NOT try to get through it with a made-up
  e-mail, a test account, or any credentials. A blocked step is a finding,
  not a failure.
- NEVER clear app data or reinstall. NEVER use a real e-mail address.

## Tools (only these)

- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
  (only type into fields that do not submit anything, e.g. to test whether
  the keyboard covers a field — never submit a form).

## Rules

- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Play the persona honestly (patience, skills, goal), but stay a tester.
- A blocked step is a finding, not the end of the test. Try what a real user
  would: scroll, go back, try another button — but never submit anything.
- Before you report that a setting does nothing, leave the screen it changes
  (back to the main screen), open that screen again and look. Many apps read
  settings only when a screen opens.
- Budget: about 30 actions, then write the report. Stop earlier only if the
  app crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (Blancoo Merchant)

1. Splash / first launch: the wordmark animation, loading state, any text
   cut off, any element overlapping another.
2. Welcome screen ("Do you have an account or open an account?"): layout,
   readability, buttons reachable and correctly labelled in the current
   language.
3. Login screen: field labels, keyboard behaviour (does it cover the login
   button or a field?), error states for empty/wrong input shown WITHOUT
   submitting (tap the button only if it cannot submit — if in doubt, do not
   tap it; report it as untested instead).
4. Language switch: switch Arabic <-> French. Is every visible string
   translated? Does Arabic flow right-to-left correctly (mirrored layout,
   no mixed-direction text, no cut labels)? Does French stay fully French?
5. Layout on THIS device: cut text, buttons hidden by the keyboard, notch
   or home bar, large text sizes, dark mode contrast (if your persona uses
   dark mode).
6. Accessibility: when `screen.py` ends with an `accessibility check` line
   (controls with no name, touch targets under 48 dp), look at those controls
   on the screenshot. Report each kind once, with the screens where you saw
   it: minor, unless it stops a task.

## Final report

Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
