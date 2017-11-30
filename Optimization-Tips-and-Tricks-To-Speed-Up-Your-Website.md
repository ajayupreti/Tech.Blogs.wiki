In this blog, I'm going to highlight ways in which you can improve the performance of your Websites.


# Page Speed
* **Keep page weight under 2MB**. Use tools.pingdom.com to check the page weight for your primary landing pages. Anything more than 2MB is too heavy.
* **Keep page requests under 50**. Every file and image on any given page is a HTTP request. The fewer the number of requests, the faster it’ll load. The average webpage has 70 requests. Use GTmetrix to see your requests.
* **Design page elements with CSS instead of background images.** Never use an image to show a button, form, or other common component on your site. CSS loads faster and is more flexible in responsive layouts.
* **Optimize images** before uploading them to your site. Tools like TinyPNG can reduce your image file sizes by 80–95% without losing resolution or image quality.
* Set up a **Content Delivery Network** to host your images and other larger files in several locations around the world. CDNs store and deliver your files from strategically located servers to maximize loading speed depending on your visitor’s physical location.
* **Minify JavaScript, HTML, and CSS** by using compiling and compression tools prior to uploading files to your website. For JavaScript, use Closure Compiler. For HTML, use HTML Minifier. For CSS, use YUI Compressor.
* **Move render-blocking JavaScript to the footer.** The only scripts that should be placed in the header are the scripts that immediately affect the design of the page.
* **Avoid landing page redirects.** Redirects trigger an additional HTTP request which delays page rendering.
* **Leverage browser caching** by setting expiry dates for pages and page types that aren’t updated often. Browser caching instructs the browser to load previously downloaded pages from the local disk rather than through the network.
* **Enable gzip compression** in your server configuration. Compression can reduce the transferred response time by 90% which improves the time to first render for your pages.



# SEO

**Google Analytics:** High Google Analytics is installed and correctly configured.
* Google Analytics
* GA Checker

**Headings logic:** Medium Heading text helps to understand the content on the current page.
*Tota11y, tab Headings

**sitemap.xml:** High A sitemap.xml exists and was submitted to Google Search Console (previously Google Webmaster Tools).
 Sitemap generator

 **robots.txt:** High The robots.txt is not blocking web pages.
* The robots.txt file
* Test your robots.txt with Google Robots Testing Tool

 **Structured Data:** High Pages using structured data are tested and are without errors. Structured data helps crawlers understand the content on the current page.
 *Test your page with the Structured Data Testing Tool

 **Sitemap HTML:** Medium An HTML sitemap is provided and is accessible via a link in the footer of your website.
 Sitemap guidelines - Google Support


# Accessibility
 **Progressive enhancement:** Medium Major functionality like main navigation and search should work without JavaScript enabled.
 * Enable / Disable JavaScript in Chrome Developer Tools

### Headings

 H1: High All pages have an H1 which is not the title of the website.
 Headings: High Headings should be used properly and in the right order (H1 to H6).

### Landmarks

**Role banner:** High <header> has role="banner".
** Role navigation:** High <nav> has role="navigation".
**Role main:** High <main> has role="main".

# More

*  Strict usage of domain with or without www
*  Correct language set in HTML tag
*  Charset is set
*  HTML is valid
*  404-page is available
*  A special print style sheet is in place