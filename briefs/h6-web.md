# Mission: log in to the web app, then test it as a real user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a phone's browser (PLATFORM=web) where
the site is already open, at its login page.

## Test account (a dedicated account for this test environment)
- Account: 13377440003
- Password: qweasd123

## Steps
1. Log in first. Tap the account field, type the account with
   `python3 scripts/web/type.py "13377440003"`, tap the password field, type the
   password the same way, then submit (tap the login button, or
   `bash scripts/web/gesture.sh enter`). Take a screenshot after every action.
2. After login, explore like the persona would: menus, main features, lists,
   forms, settings. Work toward the persona's goal from personas.json.
3. Keep testing until the report: layout on this device, error and empty states,
   confusing copy.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- Tap: `bash scripts/web/gesture.sh tap X Y` - Scroll: `bash scripts/web/gesture.sh scroll down|up`
- Swipe: `bash scripts/web/gesture.sh swipe X1 Y1 X2 Y2` - Back: `bash scripts/web/gesture.sh back`
- Submit the focused field: `bash scripts/web/gesture.sh enter`
- A drop-down list draws no picker: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- The login screen is part of the test: report anything that gets in the way (unlabelled
  fields, keyboard hiding the button, unclear errors), but try the given test account first.
- If login fails, write down the exact error on the screen, retry once, then test what is
  still reachable without login and report that login is blocked.
- A blocked step is a finding, not the end of the test. Change ONE thing at a time and retry,
  up to 4 attempts on the same step.
- Budget: about 30 actions after login, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. The login screen itself: labels, layout, keyboard behaviour, error messages.
2. After login: the persona's goal and the main features (menus, lists, forms, details).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, content under fixed
   bars, sideways scrolling, broken layout.
4. Error and empty states: wrong input, empty lists, loading that never ends.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device, and whether login succeeded.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - The persona's opinion in their own words: would they keep using it? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Login", "screens": ["01", "02"]}]}`
