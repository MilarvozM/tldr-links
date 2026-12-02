# tldr-links

One page of links to the two newest TLDR issues of every newsletter, plus a third column for any date picked in its header. It holds no TLDR content; the uBlock Origin filters in the browser remove the ads on tldr.tech itself.

The dates are worked out in the browser on every visit: TLDR names issues by their New York date and publishes on weekdays, so the page links the last two New York weekdays, today included. The third column starts at the weekday before those two, so the three dates run consecutively until another date is picked. An issue that is not out yet, or a weekend date, redirects to that newsletter's sign-up page.

## Publish

1. Create an empty GitHub repo and push this folder to it.
2. In the repo: Settings → Pages → Build and deployment → Source: Deploy from a branch, Branch: `main`, folder `/ (root)`.
3. The page appears at `https://<user>.github.io/<repo>/` within a minute or two. No Actions workflow is needed, and nothing has to run daily.

## uBlock Origin filters

```
tldr.tech##article:has(h3:has-text(/\(Sponsor\)$/))
tldr.tech##header:has(strong:has-text(Together With))
tldr.tech##article:has(h3:has-text(TLDR))
tldr.tech##article:has(a[href*="typeform.com"])
tldr.tech##div.mt-5:has(> form.signup-form)
tldr.tech##aside.brand-of-the-week-web
```

The last rule hides the boxed banner between sections, which carries both paid sponsors (AWS re:Invent) and TLDR's own reader surveys.
