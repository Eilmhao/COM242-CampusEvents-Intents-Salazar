# TODO 12 · Test Log and Reflection

Name: Franz E. Salazar Section: COM242  Date: 12/11/2026

Device or emulator used (name and API level): Medium Phone API 36.0 (API 36)
Does it have a map app? (yes / no / tested both): yes (Google Maps)

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |Event Details showed Campus Tech Expo, Seats: 40, National University Manila |Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 |Confirm: Seats: 0 should appear. Test it, then fill in what you see. |Confirm |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | 	Red error under the title field, stayed on the form|Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form |Confirm: red error under the seats field. Test it first. |Confirm |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Confirm: red error under the seats field. Test it first.|Confirm |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Seats unavailable, Venue unavailable, map button disabled|Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | Google Maps opened and searched for National University Manila|Yes |

Screenshots attached (file names): Salazar-CampusEvents-Screenshots.pdf

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

/* Answer:
An explicit Intent names the exact receiver, like EventDetailsActivity.class, so the app knows where the data goes. 
An implicit Intent doesn't name a receiver. It describes an action and some data, like viewing a geo: location, and Android finds an 
app that can handle it. We used the explicit Intent for our own screen because we own it, and the implicit Intent for the map because 
another app should handle it.
*/