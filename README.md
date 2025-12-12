# Web Summit Events Scraper
A lightweight tool for collecting structured event information from Web Summit schedules. It helps teams track sessions, speakers, and locations in a clean, machine-readable format, making event analysis and planning far easier.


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
  If you are looking for <strong>web-summit-events-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed event listings from Web Summit schedules and organizes them into structured data.
It solves the problem of manually tracking large, paginated conference agendas.
The scraper is built for analysts, developers, marketers, and researchers who need reliable event data.

### Event schedule intelligence at scale
- Collects complete session metadata from multi-page schedules
- Normalizes speaker, location, and timing details
- Outputs clean JSON ready for analysis or storage
- Designed for repeatable, large-scale data collection

## Features
| Feature | Description |
|----------|-------------|
| Paginated event parsing | Handles large schedules spread across multiple pages seamlessly. |
| Rich speaker profiles | Captures names, roles, companies, and profile images. |
| Location mapping | Extracts stage and venue information for each event. |
| Structured JSON output | Delivers clean, analysis-ready data formats. |
| Fast execution | Optimized for quick data collection with minimal overhead. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the event. |
| slug | URL-friendly event identifier. |
| title | Official event title. |
| description | Full event description text. |
| date | Event date. |
| starts_at | Event start time. |
| ends_at | Event end time. |
| location | Stage and venue details. |
| timeslot_participations | Speaker and participant information. |
| schedule_track | Track or summit category. |

---
## Example Output

    [
      {
        "id": "dfc25898-75c4-4a85-98a6-708bcc22583c",
        "slug": "navigating-the-eu-ai-act",
        "title": "Navigating the EU AI act",
        "date": "November 12",
        "starts_at": "10.10AM",
        "ends_at": "10.35AM",
        "location": {
          "name": "Stage 15",
          "venue": "Pavilion 5"
        },
        "timeslot_participations": [
          {
            "name": "Shelley McKinley",
            "job_title": "Chief Legal Officer",
            "company_name": "GitHub",
            "role": "Speaker"
          }
        ],
        "conferenceSlug": "lis24"
      }
    ]

---
## Directory Structure Tree

    Web Summit Events Scraper/
    ├── src/
    │   ├── main.py
    │   ├── parser/
    │   │   ├── events_parser.py
    │   │   └── speakers_parser.py
    │   ├── utils/
    │   │   └── http_client.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input_urls.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Event analysts** use it to collect session data, so they can analyze trends across conference tracks.
- **Marketing teams** use it to track speaker appearances, so they can identify partnership opportunities.
- **Researchers** use it to study industry topics, so they can map emerging themes.
- **Developers** use it to feed dashboards, so they can visualize schedules and participation.

---
## FAQs
**Does this scraper handle large event schedules?**
Yes. It is designed to process paginated schedules and can scale across large conferences without manual intervention.

**What format is the output data in?**
All extracted data is returned as structured JSON, making it easy to store, transform, or analyze.

**Can I customize which fields are collected?**
The parsing logic is modular, allowing developers to extend or limit fields based on their needs.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of event records per minute on standard network conditions.

**Reliability Metric:** Maintains consistent extraction accuracy across repeated runs with stable inputs.

**Efficiency Metric:** Uses minimal memory by streaming and processing events incrementally.

**Quality Metric:** Captures complete session and speaker metadata with high field consistency.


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
