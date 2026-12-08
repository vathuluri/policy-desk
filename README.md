# Policy Desk

Track your insurance policies in one place, and make insurers compete for them at renewal. One HTML file. Your data stays in your browser.

**Try it:** https://vijayathuluri.netlify.app/portfolioprojects/policy-desk.html
**Why I built it:** [Stop shopping for insurance. Make insurers shop for you.](https://vijayathuluri.netlify.app/portfolioprojects/policy-desk-notes.html)

![Comparing quotes side by side](docs/policy-desk-compare.jpg)

## What it does

- **Tracks policies**: insurer, premium, renewal date and the coverage limits that matter for each type (auto, home, renters, life, umbrella).
- **Shop it**: writes one quote request with your exact coverage, ready to send to an independent agent, direct insurers, or a comparison site.
- **Reads quotes**: paste a quote email and it pulls out the premium, limits and deductibles.
- **Compares like for like**: quotes sit next to your current policy, and anything that covers less is flagged, so a cheaper price is not a hidden downgrade.

![One question per page](docs/policy-desk-question.jpg)

The forms follow the GOV.UK Design System patterns: one question per page, check your answers before saving, and an error summary that takes focus.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

No build step, no account, no server. Policies are saved in `localStorage` under `policy-desk-v1`.

## For agents

The page exposes `window.policyDesk` (`listPolicies`, `quoteRequest`, `parseQuote`, `addQuote`) and registers the same four as WebMCP tools (`list_policies`, `get_quote_request`, `parse_quote_text`, `add_quote`) where the browser supports it.

## Limits

It does not fetch live quotes. Insurers do not offer open quote APIs to individuals, so the tool makes asking and comparing fast instead. The quote reader uses pattern matching and can miss unusual wording, so check the numbers it fills in. This is not insurance advice.

## License

MIT. The Astryx theme in `vendor/astryx` keeps its own license.
