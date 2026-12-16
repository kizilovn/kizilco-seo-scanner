# KizilCo SEO Scanner · Free SEO Audit & Backlink Checker

**[Run a free SEO audit and backlink check](https://www.kizilco.com/pages/free-seo-audit)**

Enter your website address to find issues that can keep pages out of search results. See which sites link to you, open the exact pages where those links appear and decide what to fix first. You can start in your browser without signing in to Google.

## What does the report tell you?

| Question | What to look for |
| --- | --- |
| Can search engines find my pages? | Crawl access, indexing signals, sitemaps and links between pages. |
| How might my pages appear in search? | Page titles, descriptions, headings and structured data. |
| What could make the site harder to use? | Broken links, missing image descriptions, mobile layout issues and loading hints. |
| Who links to my website? | Referring domains, verified backlinks, source pages, destination URLs and anchor text. |
| Can AI search tools access my content? | Page access and readability signals. This check cannot tell you how often an AI assistant mentions your brand. |

## How to check your website

1. **[Open the SEO scanner](https://www.kizilco.com/pages/free-seo-audit)** and enter a public website address.
2. Choose **Skip and start analysis** or connect Google Search Console and Google Analytics for additional insights.
3. Review the SEO health score and results by category. Hover over a question mark or tap it for an explanation.
4. Open **Backlinks** and choose **Verified** to see the exact pages where a link was found. Use **Check all domains** to check additional sources.

The main report usually takes up to three minutes. A larger backlink check can take longer. The report shows how many pages were discovered, selected and analyzed.

## How to read your backlink results

A referring domain is a potential source. A verified backlink is a link the scanner found on a public page. One domain can link to you from several pages, and some sites block access. The report covers the links the scanner can find and verify.

To see how many different sites link to you, choose **Verified** and **One per domain**. To investigate an individual link, open the source page and review the words around it. Use **Export CSV** to save your filtered results.

Open **Backlink history** to see when a link was first found, went missing or appeared again. If the source page blocks access, the scanner waits for more evidence before marking the link as lost.

## KizilCoBot

**What goes to OpenAI?** For optional AI recommendations, KizilCo may send public page content and technical findings collected by KizilCoBot to OpenAI. The scanner excludes Google account tokens, lists of Google properties and imported reports from Google Analytics and Search Console. See the [SEO Scanner Privacy Policy](https://www.kizilco.com/pages/seo-scanner-privacy) for details.

**Why did KizilCoBot visit my site?** KizilCo operates this crawler for user-requested SEO audits and backlink checks. It reads public pages, navigation links and sitemaps. If someone checks a different website, KizilCoBot may also visit a page on your site to confirm that it links to that website. Reports point back to the pages checked.

**How can I identify it?** Look for `KizilCoBot/1.0` in your access logs. A user agent alone cannot prove who sent a request. KizilCoBot signs HTTPS requests with Web Bot Auth. Site administrators can verify signatures using the Ed25519 public key in the [signed key directory](https://kizilco-seo-scanner-u3momh2vra-uc.a.run.app/.well-known/http-message-signatures-directory).

**How do I control access?** KizilCoBot checks robots.txt. To exclude the entire site, add the following group to the robots.txt file at the root of the relevant host.

```text
User-agent: KizilCoBot
Disallow: /
```

To exclude only one section, replace `/` with a path such as `/members/`. Use authentication for private content. If the website refuses access or requests a browser check, the scanner reports the restriction.

**Questions about a visit?** Email [KizilCo](mailto:nick@kizilco.com) with the domain, public path and time of the request, including your time zone. Omit cookies, passwords, query parameters and private report links.

## Frequently asked questions

### Can I use KizilCo SEO Scanner on its own?

Yes. The [standalone website checker](https://www.kizilco.com/pages/free-seo-audit) runs in your browser. You do not need a CRM subscription or any software installation.

### Do I need to connect Google?

No. You can audit public pages without connecting Google. The optional Google integration uses read-only access to the properties you select. [Manage Google reports](https://www.kizilco.com/pages/seo-scanner-google-connection).

### Where can I get help with a report?

Keep private report links, access codes and analytics data out of public GitHub posts. For help with a specific report, use the contact option in the scanner.

---

[**Check my website**](https://www.kizilco.com/pages/free-seo-audit) · [Scanner privacy policy](https://www.kizilco.com/pages/seo-scanner-privacy) · [KizilCo](https://www.kizilco.com/)
