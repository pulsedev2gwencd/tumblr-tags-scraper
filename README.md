# Tumblr Tags Scraper
> Tumblr Tags Scraper helps you collect detailed information about Tumblr tags, including community stats, trending activity, and engagement signals. It’s built for developers, analysts, and marketers who want clear visibility into how topics perform on Tumblr. Use it to power research, monitoring, or data-driven content decisions around Tumblr tags.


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
  If you are looking for <strong>tumblr-tags-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured data from Tumblr tag search results and community hubs.
It solves the problem of manually tracking tag popularity, engagement, and trends at scale.
It’s designed for developers, researchers, and growth teams who need reliable Tumblr tag insights.

### Why This Scraper Exists
- Gathers tag-level data that’s otherwise scattered across Tumblr pages
- Helps identify trending topics and shifts in community engagement
- Supports keyword-based research across multiple niches
- Produces structured output ready for analysis or storage

## Features
| Feature | Description |
|----------|-------------|
| Multi-tag search | Collect data for multiple Tumblr tags in a single run. |
| Tag statistics | Extract follower counts, post counts, and new post activity. |
| Engagement metrics | Capture engagement-related indicators tied to each tag. |
| Visual metadata | Retrieve header images with dimensions and colors. |
| Scalable collection | Control result size with configurable limits. |
| Proxy support | Improve stability and consistency during large runs. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| keyword | The search keyword or tag queried. |
| scrapedAt | Timestamp indicating when the data was collected. |
| tag.id | Unique identifier for the Tumblr tag. |
| tag.hubName | Human-readable name of the tag community. |
| tag.followersCount | Total number of followers for the tag. |
| tag.newPostsCount | Number of new posts recently published. |
| tag.image | Header or cover image associated with the tag. |
| tag.imageWidth | Width of the tag image in pixels. |
| tag.imageHeight | Height of the tag image in pixels. |
| tag.links | Associated navigation and reference links. |

---
## Example Output

    [
      {
        "keyword": "ai",
        "scrapedAt": "2025-01-25T03:11:27.213Z",
        "tag": {
          "id": "4107",
          "hubName": "artificial intelligence",
          "followersCount": "2.8M",
          "followersCountInt": 2764969,
          "newPostsCount": 110,
          "image": "https://64.media.tumblr.com/sample.jpg",
          "imageWidth": 640,
          "imageHeight": 760,
          "isFollowed": false
        }
      }
    ]

---
## Directory Structure Tree

    Tumblr Tags Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── tag_collector.py
    │   │   └── post_collector.py
    │   ├── parsers/
    │   │   └── tag_parser.py
    │   └── utils/
    │       └── helpers.py
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── config/
    │   └── settings.example.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Marketing teams** use it to monitor trending Tumblr tags, so they can align campaigns with active communities.
- **Content creators** use it to research popular niches, so they can publish posts with higher reach.
- **Data analysts** use it to track engagement metrics over time, so they can spot growth patterns.
- **Researchers** use it to study online communities, so they can analyze topic evolution.

---
## FAQs
**Does this scraper support multiple tags at once?**
Yes, you can provide a list of keywords and collect data for all of them in a single run.

**Can I limit how much data is collected?**
Absolutely. You can control the maximum number of items returned using a configurable limit.

**Is the output suitable for analytics tools?**
Yes. The structured format works well with data warehouses, dashboards, and spreadsheets.

**Does it handle large-scale runs reliably?**
It’s designed with stability in mind and supports proxy usage for higher-volume collection.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 50 tag records per keyword in a single execution with consistent response times.

**Reliability Metric:** Maintains a high success rate across repeated runs with minimal failed requests.

**Efficiency Metric:** Optimized data extraction minimizes redundant requests and reduces runtime overhead.

**Quality Metric:** Captures complete tag profiles, including engagement, visuals, and metadata, with strong consistency across outputs.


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
