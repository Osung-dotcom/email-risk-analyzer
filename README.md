# Email Risk Analyzer

Checks fake emails for phishing / scam signs and gives a risk score.

## Rules
- Urgent words (urgent, immediately, suspended, blocked, 24 hours) = +10
- Requests password / OTP / bank details = +25
- Shortened link (bit.ly, tinyurl, t.co) = +15
- Raw IP link (http://192.168...) = +25
- Insecure http:// link = +10
- Fake brand domain (paypa1, g00gle, amaz0n) = +25
- Attachment + urgent tone = +10

## Labels
- 0-24 = Low (Safe)
- 25-49 = Medium (Suspicious)
- 50+ = High (Suspicious)

## How to run
python email_analyzer.py

## Results (10 emails: 5 Safe, 5 Suspicious)

| ID | Expected | Score | Label | Match? |
|----|----------|-------|-------|--------|
| 1 | Safe | 0 | Low | YES |
| 2 | Safe | 0 | Low | YES |
| 3 | Safe | 0 | Low | YES |
| 4 | Safe | 0 | Low | YES |
| 5 | Safe | 10 | Low | YES |
| 6 | Suspicious | 75 | High | YES |
| 7 | Suspicious | 60 | High | YES |
| 8 | Suspicious | 70 | High | YES |
| 9 | Suspicious | 65 | High | YES |
| 10 | Suspicious | 45 | Medium | YES |

Accuracy: 10/10 matched.

## False Alarm / Miss Analysis

Email 5 (Safe - "Lunch on Friday?") scored 10 because it contains the word "now" in "Let me know".
This is a false alarm trigger - the word "now" alone is not dangerous, but our rule counts it as urgent.
It still stayed Low, so it did not change the final label, but it shows the rule is too simple.

Improvement: Only count "now" as urgent if it is with other urgent words like "pay now" or "verify now", not alone.

## Sample Data
All emails in sample_emails.csv and in the code are fake, made for this task. No real emails used.
