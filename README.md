# TechFoundHer build platform landing page

One-pager: founder readiness scorecard and waitlist, plus a partner enquiry form. Static HTML, no build step. Netlify Forms capture both.

## Forms (Netlify Forms)
- `founder-waitlist`: first-name, email, building, consent, score (0 to 100), band, weakest, plus one 0 to 3 score per dimension (problem, customer, product, build, safe, scale, money, investable).
- `partner-enquiry`: name, email, organisation, org-type, founders-per-year, interest, stuck.
- Turn on email notifications per form in Netlify: Site configuration > Forms > Notifications.

## Deploy (same pattern as inside-edge-site)
1. Create a GitHub repo (e.g. `cavalry-site`), push this folder to a `live-site` branch.
2. In Netlify: Add new site > Import from Git > pick the repo, branch `live-site`, publish directory `/`, no build command.
3. Submit each form once on the live URL to check both appear under Forms.

## To change before going live
- Add a privacy policy link in the footer (GDPR, since we collect emails).
- The waitlist promises a "full breakdown" email. Set up that email (Netlify notification > Zapier or similar) or soften the line.
