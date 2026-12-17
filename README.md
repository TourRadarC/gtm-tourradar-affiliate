# TourRadar LinkPlugin for Google Tag Manager

A Google Tag Manager tag template for TourRadar affiliate partners. It links
the first mention of each country and natural destination in your articles
(for example "Scotland", "Italy" or "Papua New Guinea") to the matching tours
on TourRadar. The links carry your TourRadar partner ID, so you earn
commission on bookings made through them.

You need a TourRadar partner ID. Don't have one? Sign up at
https://dashboard.api.b2b.tourradar.com/registration/ambassador

## Setup

1. In Google Tag Manager, go to **Templates → Tag Templates → Search
   Gallery**, find **TourRadar LinkPlugin** and add it to your workspace.
2. Go to **Tags → New**, choose **TourRadar LinkPlugin** as the tag type and
   enter your partner ID.
3. Trigger: **All Pages** (or only the pages with your articles).
4. **Single-page apps** (pages change without a full page load): also add a
   **History Change** trigger. The tag then links the new page's content.
5. Preview, then publish the container.

## Settings

| Setting | Default | |
| --- | --- | --- |
| TourRadar partner ID | (required) | From your TourRadar partner dashboard. |
| Language of your articles | English | Which destination names are linked: English, German, Spanish, French or Dutch. |
| Advanced → Content selector | empty | A CSS selector for your article body, if TourRadar doesn't find the article itself. |

## What it does

The tag loads the TourRadar LinkPlugin script from
`https://assets.api.b2b.tourradar.com/affiliate/js/tourradar-affiliate.js`,
the same script as TourRadar's embed code. After the page has loaded:

- it finds the article on the page (not the header, navigation, sidebar,
  footer, comments or related posts) and asks TourRadar whether the page is
  suitable for links (for example travel, food or events). For that it sends
  the page's address, title and the first 2,000 characters of the article
  text to `api.b2b.tourradar.com`;
- on suitable pages, it links the first mention of each destination, at most
  10 per page. Links open in a new tab and get `rel="sponsored noopener"`.
  It never changes existing links, headings or code. To keep a section
  without links, add `data-no-autolink` to its HTML element.

Links are added in the visitor's browser, so search engines only see them if
they render JavaScript.

## Statistics

Statistics help us improve the LinkPlugin: they show us where destination
matching and link placement fall short. On pages with TourRadar links, the
visitor's browser sends TourRadar (`collector.tourradar.com`, passed on to
TourRadar's analytics provider Amplitude) one event when the page is viewed,
with the TourRadar links on it, and one when such a link is clicked. Events contain the page
address (without query string), the links, your partner ID, the language and
the script version. No cookies are set and nothing is stored on the visitor's
device. IP addresses are not passed on to Amplitude.

**Consent:** statistics are sent only if Google Consent Mode's
`analytics_storage` is granted when the tag fires, so visitors who decline
statistics in your cookie banner are not counted. If your site doesn't use
Consent Mode, consent counts as granted. Where the law requires consent for
statistics (for example in the EU and UK), make sure your consent banner
sets Consent Mode. Links work the same either way.

* TourRadar privacy policy: https://www.tourradar.com/privacy
* TourRadar terms and conditions: https://www.tourradar.com/terms-conditions
* Amplitude privacy policy: https://amplitude.com/privacy

## Content Security Policy

If your site has a Content Security Policy, allow
`https://assets.api.b2b.tourradar.com` in `script-src` and `connect-src`, and
`https://api.b2b.tourradar.com` and `https://collector.tourradar.com` in
`connect-src`.

## Permissions

The template asks Google Tag Manager for:

- **Injects scripts:** only the TourRadar LinkPlugin script above;
- **Accesses global variables:** reads and writes `TourRadarAffiliateConfig` (the
  tag's settings for the script), reads `TourRadarAffiliate.version` and
  calls `TourRadarAffiliate.run` (to link new content when the tag fires
  again);
- **Accesses consent state:** reads `analytics_storage`.

## Support

Open an issue in this repository.

## License

Apache License 2.0, see [LICENSE](LICENSE).
