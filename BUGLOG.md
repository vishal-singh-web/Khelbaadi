# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Mehul says that board at Vijay nagar says "Fri-Sat open till 12". But the site does not show any 11 pm slot on Saturday. Is the board wrong? | The function `openHours()` in `src/slots.js` was wrong, the data had a different property for saturday and sunday as `lateClose` to determine the close timing of lateClosing days but function was totally ignoring that. | I made the `close` timing dynamic and if `venue.lateClose.days` included the selected date than the close timing changes according to the data or else the previous behaviour is maintained. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot'" |
| 2 | C3 | Owner says 5 pm is peak, it should be Rs 1,400 instead of Rs 800 | The function `priceFor()` inside `src/pricing.js` was wrong, it was fixed to have peak time when `hour>17`. | I changed `hour>17` to `hour>=17` to include 5pm as peak hour. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | Pooja saw that when `+91` is typed before a phone number than it shows a error message that the number is invalid while works without it. | The function `normalisePhone()` in `src/phone.js` was wrong, it failed to normalize numbers starting from +91, 91 or 0. | I modified the function that if the phone number starts with any of these slice first 3(+91)/2(91)/1(0) letters from that phone number string to make it a normal 10-digit number. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" uses +91 format when testing |

## The migration I added

File name, what it creates, and why a check in JavaScript alone could not stop double bookings.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

I learned we can make a number to string in Indian grouping format, it's a very interesting finding.
