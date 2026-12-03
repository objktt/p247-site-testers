# Mission: a first visitor on produce247.app, on a phone

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). With PLATFORM=web you drive a phone's browser where
https://produce247.app is already open. Produce 247 is a Mac app (an AI
"producer friend" inside Ableton Live). The site is in Korean, with an `EN`
toggle at the top.

Goal: walk the path a first-time visitor takes, and report precisely and
verifiably what gets in the way. Play the persona honestly, but stay a tester.

## The path to test, in order
1. Understand the product: what it is, who it is for, what it costs, what is
   needed (Mac, Ableton Live). Note anything unclear on this screen size.
2. Listen to the demo: find the "데모 듣기" / demo section and tap "데모 재생"
   (Play demo). Report whether playback starts, whether there is visible
   feedback (playing state, progress, pause), and whether it can be stopped.
   You cannot hear audio: judge from what the screen shows.
3. The free sample pack: find "샘플팩 무료로 받기" (Get the free sample pack) and
   tap it. It opens a Polar checkout page (buy.polar.sh).
   **STOP there.** Take a screenshot of the Polar page, scroll it once to see
   what it asks for, then go `back`. Do not type anything on Polar.
4. The beta sign-up section (#beta, "베타 신청"): look at the form, the drop-down
   of music programs and the button. Open the drop-down if you like.
   **Do not type an e-mail and do not submit the form.**
5. With what budget is left: pricing toggle (연간 / 월간), the "7일 무료로 시작" and
   "Mac용 다운로드" buttons (what do they do on a phone?), FAQ, footer links
   (약관 / 개인정보 / 환불). Persona `p247-en` also switches to English with `EN`
   first and checks that everything on the path is translated.

## HARD RULES (these override everything else)
- NEVER type an e-mail address, a name, a card number or any text into any form,
  on produce247.app or on Polar. NEVER press a submit / pay / sign-up /
  "베타 신청" submit button. NEVER create an account anywhere.
- On a Polar (polar.sh) page: screenshot, scroll, back. Nothing else.
- Leave produce247.app only for the Polar step; if a link takes you elsewhere,
  screenshot it and go back.
- Write everything under `results/<persona>/`. Nothing else.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...;
  positions in CSS pixels). It also prints the address, how far the page is scrolled
  and what went wrong since the last one (console errors, failed requests).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- `python3 scripts/web/type.py` exists but you must NOT use it in this mission.
- A link to a blocked host is not loaded: the screen says where it would have gone. A link
  that opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding, not the end of the test: write it down, then try what a real
  user would (scroll, go back, another button), one change at a time.
- Budget: about 35 actions, then write the report.
- For each issue, say what you saw (screenshot number, exact text on screen, console error
  line if any), so a human can decide if it is a real bug or a limit of the test browser
  (emulated WebKit/Chromium on Linux, no sound output).

## What to check on THIS device
Cut or overlapping text, buttons off screen or under fixed bars, sideways scrolling,
tap targets too small, dark mode contrast, text too small to read for your persona,
anything that only works on a Mac/desktop without saying so.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - The path, step by step (1 to 5): reached or not, with screenshot numbers.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic),
     and the evidence (text on screen, console/network error).
   - The persona's opinion in their own words: would they try the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Demo", "screens": ["05", "06"]}]}`
