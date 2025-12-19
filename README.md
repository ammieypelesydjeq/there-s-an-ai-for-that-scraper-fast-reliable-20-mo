# There's An AI For That Scraper
> A fast and reliable scraper that turns There’s An AI For That pages into a clean, structured dataset of AI tools. It helps teams map AI categories, discover new products, and build searchable catalogs with rich engagement signals.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>there-s-an-ai-for-that-scraper-fast-reliable-20-mo</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured AI tool data from There’s An AI For That pages, including frontpage listings, category views, and keyword searches.
It solves the problem of manually collecting and organizing fast-changing AI tool directories.
It’s built for researchers, founders, marketers, and developers who need accurate AI market data at scale.

### AI Tool Discovery & Market Mapping
- Converts dynamic AI tool listings into normalized datasets
- Supports frontpage, category, and search-based discovery
- Deduplicates tools across multiple source pages
- Produces export-ready data for analytics and publishing
- Designed for predictable, capped data collection runs

## Features
| Feature | Description |
|----------|-------------|
| Multi-page coverage | Collects data from frontpage, categories, and keyword searches. |
| Automatic deduplication | Ensures each AI tool appears only once across runs. |
| Streaming collection | Saves results continuously as new tools are discovered. |
| Result capping | Limits total collected tools for controlled datasets. |
| Rich metadata | Captures ratings, views, saves, images, and links. |
| Export-ready output | Works seamlessly with analytics and content pipelines. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| name | Display name of the AI tool. |
| description | Short summary describing the tool’s purpose. |
| id | Numeric identifier when available. |
| task | Primary category or task label. |
| launchDate | Visible launch date text. |
| releaseDateRelative | Relative release time (e.g., months ago). |
| rating | Average user rating score. |
| views | Normalized view count. |
| saves | Normalized save or favorite count. |
| internalUrl | Tool detail page URL. |
| externalUrl | Official website URL. |
| iconUrl | Tool icon image link. |
| screenshotUrl | Screenshot or cover image URL. |
| searchKeyword | Context keyword or category source. |

---
## Example Output

    [
          {
            "name": "Mentio",
            "description": "Generate relevant, natural replies that mention your product where it fits.",
            "id": 123456,
            "task": "Marketing",
            "launchDate": "May 2025",
            "rating": 4.9,
            "views": 23450,
            "saves": 1189,
            "releaseDateRelative": "4 months ago",
            "externalUrl": "https://example.com",
            "internalUrl": "https://theresanaiforthat.com/tool/mentio/",
            "iconUrl": "https://theresanaiforthat.com/media/mentio/icon.png",
            "screenshotUrl": "https://theresanaiforthat.com/media/mentio/screen.jpg",
            "searchKeyword": "marketing"
          }
        ]

---
## Directory Structure Tree

    theres-an-ai-for-that-scraper/
    ├── src/
    │   ├── main.js
    │   ├── collectors/
    │   │   ├── pageScanner.js
    │   │   └── toolParser.js
    │   ├── dedupe/
    │   │   └── normalize.js
    │   ├── exporters/
    │   │   └── datasetWriter.js
    │   └── config/
    │       └── defaults.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Market researchers** use it to map AI tool categories, so they can track trends and gaps.
- **Startup founders** use it to analyze competitors, so they can position products effectively.
- **Content curators** use it to build “best AI tools for X” lists, so they can publish faster.
- **Growth teams** use it to generate outreach lists, so they can find partnership opportunities.
- **Developers** use it to feed dashboards, so they can monitor AI ecosystem changes.

---
## FAQs
**Can I collect data from multiple categories at once?**
Yes. You can provide multiple category or search URLs in a single run, and the scraper will merge and deduplicate results automatically.

**How do I control the dataset size?**
You can set a maximum item limit to cap the total number of collected tools, keeping runs predictable and manageable.

**Does it handle duplicate tools across pages?**
Yes. Built-in normalization ensures the same tool isn’t saved more than once, even if it appears in multiple categories.

**What formats can I use the output in?**
The dataset structure is designed to work easily with JSON, CSV, spreadsheet tools, and analytics systems.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of tool cards per minute on standard category pages.

**Reliability Metric:** Maintains a high success rate across long-running discovery sessions with stable output.

**Efficiency Metric:** Minimizes redundant processing through streaming saves and early deduplication.

**Quality Metric:** Produces consistently complete tool records with accurate metadata and links.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
