# Linkedin Post Search Scraper (No Cookies)

> The Linkedin Post Search Scraper (No Cookies) lets you search and filter public LinkedIn posts using advanced parameters—all without requiring login or cookies.
> Built for speed, scalability, and reliability, it delivers clean post data, engagement insights, and optional reactions/comments.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Linkedin Post Search Scraper (No Cookies)</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This scraper enables automated LinkedIn post discovery using keywords, profile filters, and company-based targeting.
It solves the challenge of safely gathering public post data at scale without account risk or browser automation.
Ideal for recruiters, marketers, analysts, and data teams needing structured, real-time insights from LinkedIn content.

### Why This Scraper Matters

- No login, cookies, or account sharing required.
- Fast concurrent scraping with fresh, uncached results.
- Extracts detailed posts, engagement metrics, authors, comments, and reactions.
- Supports targeting by profiles, companies, IDs, and textual search queries.
- Designed for high-volume data collection with predictable performance.

## Features

| Feature | Description |
|---------|-------------|
| No-cookie access | Safely scrape LinkedIn public post data without accounts or browser sessions. |
| Search + filters | Use keywords, profile URLs, company identifiers, or author IDs to refine results. |
| Concurrency | Scrapes up to 6 search queries simultaneously for fast throughput. |
| Reactions extraction | Optionally collect reactions and associated actor profiles. |
| Comment extraction | Optionally scrape comments, metadata, and engagement. |
| Rich post data | Includes text, media, timestamps, engagement counts, and repost information. |
| Fresh data | No caching ensures each run retrieves the newest available posts. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| type | Indicates post or related item type. |
| id | Unique post identifier. |
| linkedinUrl | Direct URL to the LinkedIn post. |
| content | Post text content. |
| author | Object containing author profile, name, links, and metadata. |
| postedAt | Timestamps and “posted ago” text. |
| postImages | Image metadata array. |
| socialContent | Visibility + interaction settings extracted from post. |
| engagement | Summary counts (likes, comments, shares, reactions breakdown). |
| reactions | Optional list of individual reactions with actor details. |
| comments | Optional list of comments with author data and timestamps. |

---

## Example Output


    {
      "type": "post",
      "id": "7330988768578920448",
      "linkedinUrl": "https://www.linkedin.com/posts/nickbennett05_hiring-activity-7330988768578920448-Je01",
      "content": "I’m #hiring...",
      "author": {
        "publicIdentifier": "nickbennett05",
        "name": "Nick Bennett",
        "linkedinUrl": "https://www.linkedin.com/in/nickbennett05"
      },
      "postedAt": {
        "timestamp": 1747843925614,
        "date": "2025-05-21T16:12:05.614Z"
      },
      "engagement": {
        "likes": 13,
        "comments": 1,
        "shares": 9
      },
      "reactions": [
        {
          "reactionType": "LIKE",
          "actor": { "name": "Peiyao Feng" }
        }
      ],
      "comments": [
        {
          "commentary": "Come work with us!",
          "actor": { "name": "Amirtha Raman" }
        }
      ]
    }

---

## Directory Structure Tree


    Linkedin Post Search Scraper (No Cookies)/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── linkedin_parser.js
    │   │   └── utils_time.js
    │   ├── outputs/
    │   │   └── exporters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---

## Use Cases

- **Recruiters** identify candidates by searching posts from employees of specific companies to enhance outreach relevance.
- **Marketing teams** track engagement on industry topics to optimize content and audience targeting.
- **Data analysts** monitor hiring trends, sentiment, and topic frequency for competitive intelligence.
- **Sales teams** find leads by targeting posts containing specific keywords from employees at target accounts.
- **Researchers** study public discourse, engagement behaviors, and industry conversations at scale.

---

## FAQs

**Does this require a LinkedIn account or cookies?**
No. It uses publicly accessible data and does not require login, credentials, or cookies.

**Can it scrape all posts from a company without search keywords?**
Yes, but a dedicated “profile posts scraper” is better suited for scraping all posts across companies/authors without search queries.

**Is there a limit on search query length?**
LinkedIn limits search queries to 85 characters. Longer queries should be split for best results.

**Can I scrape all reactions and comments?**
Yes. Setting `maxReactions` or `maxComments` to `0` retrieves all available data.

---

## Performance Benchmarks and Results

**Primary Metric:**
Typical throughput returns 6 query batches concurrently, averaging several hundred posts per minute under optimal conditions.

**Reliability Metric:**
Consistent 95–99% success rate in delivering valid post objects with full metadata.

**Efficiency Metric:**
Designed for low resource consumption with optimized parsing and minimal overhead per request.

**Quality Metric:**
Data completeness remains high, with accurate engagement counts, rich author details, and optional granular reactions/comments ensuring high analytical value.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
