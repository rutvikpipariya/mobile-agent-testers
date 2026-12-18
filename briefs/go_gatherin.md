# Brief: Go GatherIn (events app, host and guest)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the account steps and the goal change.

## Account

- Never use a real person's name or email, and never use a phone number other than yours below.
- On the login screen tap "Create Account" and register a new user:
  - Name: your persona's first name plus "Tester".
  - Email: `<your persona id>-<4 random digits>@yopmail.com`, for example `anna-4821@yopmail.com`.
  - Phone Number: use only the number for your persona id:
    - anna: `2929292929`
    - malik: `7979797979`
    - clara: `5422754227`
    - jonas: `5353535353`
  - Skip the profile photo unless the screen requires one.
- The OTP is always `2235` for these numbers. Type it on the OTP screen and tap "Submit".
- If the code was sent to the email instead, open the phone's browser at
  `https://yopmail.com/?login=<the part before @>`, read the 4-digit code, then return to the app.
- If your phone number is already registered, go back to the login screen, sign in with
  that number and OTP `2235`, and report that as a note, not a bug. If the email is taken,
  pick new digits for it.
- Later, to sign in again, use the same phone number with OTP `2235`.
- Report any trouble in the sign-up or OTP steps as findings.

## Goal, as your persona

1. Host: create an event with a title, a date and time, a location and a cover image,
   pick a template, add one schedule item, then send the invitation. Note the event code.
2. Open the event details, the guest list, the gallery and the event chat. Send one chat message.
3. Guest: from the Join Event tab, join with the event code you noted (or any code the
   app shows you). Report what a guest sees.
4. Open Notifications and Profile, edit your profile name, then log out and sign in again
   with your phone number and OTP `2235`.

## Out of scope

- Never tap "Delete Account".
- Do not send invitations to phone contacts, and decline the contacts permission.
- Do not share or download outside the app, and do not make payments or send gifts.
