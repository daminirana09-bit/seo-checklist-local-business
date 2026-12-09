# 🤖 AI Search (AEO) Readiness Checklist — by Solvix Web

A 12-point checklist to help AI assistants (ChatGPT, Gemini, Perplexity, Google AI Overviews) understand and recommend your business.

| # | Check | How to check |
|---|-------|--------------|
| 1 | One clear "who we are, where we are, who we serve" line at the top of the homepage | Read your homepage's first screen. Can a stranger say what you do and where in 5 seconds? |
| 2 | FAQ section written as real customer questions with direct answers | Compare your FAQ with questions customers actually ask on WhatsApp / calls |
| 3 | `FAQPage` schema on the FAQ section | [Google Rich Results Test](https://search.google.com/test/rich-results) |
| 4 | `LocalBusiness` (or `Organization`) schema with name, address, phone, hours | [Schema.org Validator](https://validator.schema.org/) |
| 5 | Same Name, Address, Phone (NAP) on website, Google Business Profile, LinkedIn, Facebook, directories | Search your business name and compare each listing |
| 6 | Complete Google Business Profile (categories, services, photos, hours) | Open your profile in Google Maps and fill every empty field |
| 7 | Reply to every review | Google Business Profile → Reviews |
| 8 | Detailed About page: founder, since when, location, services, areas served | Read it as a new visitor |
| 9 | One page per service, each answering "what, who for, how much / how it works" | List your services and check each has its own page |
| 10 | Same short brand description on every profile | Compare bios on Google, LinkedIn, Instagram, Facebook |
| 11 | Fast, mobile-friendly pages | [PageSpeed Insights](https://pagespeed.web.dev/) |
| 12 | Mentions on trusted sites (local news, associations, partners, guest articles) | Search `"your business name" -site:yourdomain.com` |

Optional: add an `llms.txt` file at your domain root summarising who you are and your key pages. It is an emerging proposal, not an official standard.

## Ready-to-use schema templates

Copy-paste JSON-LD files are in [`schema-templates/`](schema-templates/). Replace every `{{PLACEHOLDER}}`, wrap the JSON in `<script type="application/ld+json"> ... </script>` and add it to your page. Then test with the Rich Results Test and the Schema.org Validator.

---

Need help? Solvix Web, a digital marketing company in India serving clients worldwide.
👉 WhatsApp: +91 8219060177 · Website: [solvixweb.in](https://www.solvixweb.in)
