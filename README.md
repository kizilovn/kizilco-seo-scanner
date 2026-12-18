# KizilCo SEO Scanner

**[Run a free SEO audit and backlink check](https://www.kizilco.com/pages/free-seo-audit#seo-check)** · [What’s new](CHANGELOG.md) · [Privacy](https://www.kizilco.com/pages/seo-scanner-privacy)

Find out which pages search engines can reach, what needs fixing and where other sites link to yours. KizilCo develops and operates this free online scanner. You can check a public website without installing anything or signing in to Google.

[![KizilCo SEO Scanner with a field for your domain and the Check my site button](https://github.com/user-attachments/assets/c3955f00-2188-4926-836f-11e4f3d8644e)](https://www.kizilco.com/pages/free-seo-audit#seo-check)

## Check your website

1. [Enter your domain](https://www.kizilco.com/pages/free-seo-audit#seo-check) and select **Check my site**.
2. Choose **Skip and start analysis** for a public scan. To include your own search and traffic data, connect Google Search Console and Google Analytics instead.
3. Start with **SEO Health Score** and the results by category. Hover over a label or number, or tap a question mark on your phone, to see what it means.

**Does your site redirect?** Check the destination shown in the report. Select the **Scan** button with the new domain to start a separate audit. To enter a different address, choose **New analysis**.

## How to read your report

![Sample report for example.com showing page titles, descriptions and image alt text, with a recommendation to describe three images](https://github.com/user-attachments/assets/c9d00581-69dc-461f-84b1-9ad1a14b8a2c)

In this example, all ten pages passed the title check, but three product images lack descriptions. Start with those images. Describe the product details a shopper would miss if they couldn’t see the photo.

| Your question | Where to look |
| --- | --- |
| How much of my site was reviewed? | Compare **URLs discovered**, **Pages selected** and **Pages analyzed**. The findings cover the pages the scanner could assess. |
| Can search engines find my pages? | Review access restrictions, indexing signals, sitemaps and internal links. |
| What might appear in search results? | Check page titles and descriptions for missing or repeated text. |
| What could frustrate a visitor? | Check broken links, mobile layout, loading issues and missing image descriptions. |
| Can AI search tools read my content? | Review the access and readability findings. They don’t measure how often AI tools mention your brand. |

If a site restricts access, the scanner may show a partial report. Check the date on any archived homepage before using it to plan changes.

## Share your results or ask for help

Below **Potential competitors**, choose an action.

- **Share this report** opens your sharing options. You can share the full HTML file on supported devices or download it to forward later. The file includes page details. For a shorter version, choose **Create public link**. Anyone with the link can read the summary. Page details and Google data stay private. Use **Disable link** to stop access to the summary.
- **Send this report to your email** opens the email form. Enter your address and choose **Send my report** to receive a private link.
- **Fix SEO issues** takes you to the estimate form. Enter your name and email, then check the consent box and submit the form if you want KizilCo to contact you.

## Check who links to you

Open **Backlinks** and keep the report open. Source checks run automatically and can continue after the main report is ready. You can review available results while you wait.

- **Domains in index** counts potential sources. **Verified links** counts individual links found on pages the scanner could read. A blocked page leaves the link’s status unknown.
- Choose **Verified** and **One per domain** to see distinct referring sites. Open a source page to see the link in context. Use **Export CSV** to save your filtered results.
- Open **Backlink history** to see which links were found, lost or restored.

## Privacy and Google access

To display competitor icons, your browser requests them from Google. Google sees your IP address and the competitor’s domain. The request excludes your report link and contact details.

Google access is optional and read-only for the properties you select. [Manage Google reports](https://www.kizilco.com/pages/seo-scanner-google-connection).

For optional AI recommendations, KizilCo may send public page content and technical findings to OpenAI. Google account tokens, property lists and imported Analytics and Search Console reports are excluded. See the [scanner privacy policy](https://www.kizilco.com/pages/seo-scanner-privacy).

Keep private report links, access codes and analytics data out of GitHub issues. For help with a report, use the contact option in the scanner.

## KizilCoBot

KizilCoBot visits public pages for website audits and backlink checks. It may visit your site to verify a link to another domain.

**Verify a visit.** Look for `KizilCoBot/1.0` in your logs. A user agent alone cannot confirm a request’s origin. Site administrators can verify signed HTTPS requests using the public key in the [Web Bot Auth directory](https://bot.kizilco.com/.well-known/http-message-signatures-directory).

**Control access.** To exclude your site from KizilCoBot visits, add this group to the `robots.txt` file at the root of your site.

~~~text
User-agent: KizilCoBot
Disallow: /
~~~

For questions about a visit, [contact KizilCo](mailto:nick@kizilco.com) with the domain, public path and time of the request, including your time zone. Omit passwords, cookies, query parameters and private links.

---

**[Check my website](https://www.kizilco.com/pages/free-seo-audit#seo-check)** · [View scanner updates](CHANGELOG.md)
