# Transactional Email & SMTP API Pricing Benchmarks (2026 Dataset)

Structured MIT-licensed CSV + JSON pricing dataset of **140 verified transactional email, SMTP relay, and marketing email API providers** (Resend, Postmark, AWS SES, Mailgun, Brevo, Mailcoach, and self-hosted alternatives) with free quotas and modeled monthly cost at 50K, 250K, and 1M emails.

- **Interactive Email Volume Bill Calculator:** [PostRoute Email API Directory](https://postroute.windseed.app/?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=transactional-email-smtp-api-pricing-2026-dataset)
- **Files:** `data/transactional-email-pricing-2026.csv` and `data/transactional-email-pricing-2026.json`
- **Notice:** Informational snapshot verified December 2026. Always confirm current pricing and sending limits on each vendor's official site.

## Quick Preview (First 15 of 140 Providers)

| Provider | Free Tier | 50K / mo | 250K / mo | 1M / mo | Self-Hostable |
| --- | --- | ---: | ---: | ---: | --- |
| [Resend](https://resend.com/) | 3,000/mo free | $20 | $90 | $400 | False |
| [Postmark](https://postmarkapp.com/) | 100/mo dev tier | $55 | $245 | $695 | False |
| [Amazon SES](https://aws.amazon.com/ses/) | 3,000/mo (12-mo free) | $5 | $25 | $100 | False |
| [Mailgun](https://www.mailgun.com/) | 100/day free | $35 | $215 | $700 | False |
| [Twilio SendGrid](https://sendgrid.com/) | 60-day trial | $20 | $199 | $750 | False |
| [Brevo Transactional](https://www.brevo.com/) | 300/day free | $35 | $159 | $520 | False |
| [MailerSend](https://www.mailersend.com/) | 3,000/mo free | $35 | $165 | $540 | False |
| [Mailtrap Email Sending](https://mailtrap.io/) | 1,000/mo free | $15 | $110 | $420 | False |
| [Isent](https://isent.dev/) | 5,000/mo free | $12 | $95 | $350 | False |
| [Zoho ZeptoMail](https://www.zoho.com/zeptomail/) | 10k free credits | $13 | $63 | $250 | False |
| [SMTP2GO](https://www.smtp2go.com/) | 1,000/mo free | $15 | $130 | $480 | False |
| [Mailjet](https://www.mailjet.com/) | 6,000/mo (200/day) | $27 | $165 | $580 | False |
| [AhaSend](https://ahasend.com/) | 1,000/mo free | $25 | $110 | $390 | False |
| [MailPace](https://mailpace.com/) | No free tier | $29 | $149 | $499 | False |
| [Loops](https://loops.so/) | 1,000 contacts / 4k sends | $49 | $199 | $599 | False |

## Quick Usage (Python)
```python
import json
items = json.load(open("data/transactional-email-pricing-2026.json"))["items"]
cheapest_50k = sorted([p for p in items if isinstance(p.get("priceAt50kUsd"), (int, float))], key=lambda x: x["priceAt50kUsd"])[:10]
for p in cheapest_50k:
    print(f"{p['name']}: ${p['priceAt50kUsd']}/mo at 50K emails")
```

## Related Commercial SaaS & App Research Datasets (WindSeed)

- **500 Verified Paid Micro-SaaS & Extensions CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/niche-database?from=gh-email-pricing-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **300 Verified Paid Chrome Extensions & US iOS Apps CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/app-niches-database?from=gh-email-pricing-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **WindSeed All-Access Pro (128+ Local Tools + Both 2026 Datasets):** [View Plans](https://windseed.app/pricing?from=postroute) — `$19/mo` or `$74.25` first year with `WELCOME25`

## License

MIT License.
