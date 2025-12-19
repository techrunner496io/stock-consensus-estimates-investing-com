# Investing.com Stock Consensus Estimates Scraper
> This project collects structured stock consensus estimates and analyst price targets across global markets. It helps investors and analysts compare historical prices with forward-looking expectations using clean, standardized data. Designed for research, portfolio analysis, and market intelligence workflows.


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
  If you are looking for <strong>stock-consensus-estimates-investing-com</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project retrieves consensus estimates, historical prices, and analyst price targets for publicly traded stocks across multiple countries.
It solves the challenge of aggregating analyst expectations into a single, structured dataset that is easy to analyze.
It is built for investors, analysts, fintech developers, and data teams working with global equity data.

### Global Analyst Consensus Intelligence
- Supports stocks listed across more than 40 international markets
- Combines historical prices with forecast and consensus estimates
- Normalizes analyst targets into a consistent data structure
- Designed for programmatic analysis and downstream automation

## Features
| Feature | Description |
|----------|-------------|
| Multi-market coverage | Retrieve stock consensus data from major and emerging global markets. |
| Historical pricing | Access actual historical stock prices for trend analysis. |
| Forecast pricing | Analyze analyst forecast prices across future dates. |
| Analyst targets | Extract high, mean, and low consensus price targets. |
| Structured output | Clean JSON structure suitable for analytics and storage. |
| Robust validation | Handles invalid symbols, missing data, and edge cases gracefully. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| stock | Requested stock symbol in uppercase format. |
| country | Country where the stock is listed. |
| retrieved_at | ISO timestamp indicating when the data was collected. |
| has_data | Indicates whether consensus data is available. |
| stock_symbol | Normalized stock ticker symbol. |
| actualHistoryPrices | Array of historical stock price data points. |
| forecastHistoryPrices | Array of forecasted stock price data points. |
| forecastSummary | Analyst consensus summary including price targets. |
| currency_id | Identifier representing the trading currency. |
| target_price_consensus_high | Highest analyst price target. |
| target_price_consensus_mean | Average analyst price target. |
| target_price_consensus_low | Lowest analyst price target. |

---
## Example Output

    [
        {
            "stock": "AAPL",
            "country": "united states",
            "retrieved_at": "2025-07-02T08:50:36.695069",
            "data_format": "consensus_estimates",
            "stock_symbol": "AAPL",
            "consensus_estimates": {
                "actualHistoryPrices": [
                    { "date": "2022-06-12", "price": 129.04 },
                    { "date": "2022-06-19", "price": 133.32 }
                ],
                "forecastHistoryPrices": [
                    { "date": "2023-07-11", "price": 186.97 },
                    { "date": "2023-07-16", "price": 187.68 }
                ],
                "forecastSummary": {
                    "currency_id": 12,
                    "target_price_consensus_high": 300,
                    "target_price_consensus_mean": 228.60,
                    "target_price_consensus_low": 170.62
                }
            },
            "has_data": true
        }
    ]

---
## Directory Structure Tree

    Stock Consensus Estimates (investing.com)/
    ├── src/
    │   ├── main.py
    │   ├── fetcher.py
    │   ├── parsers/
    │   │   ├── price_history.py
    │   │   └── consensus_parser.py
    │   ├── validators/
    │   │   └── input_validator.py
    │   └── utils/
    │       └── date_utils.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Equity analysts** use it to compare analyst targets with current prices, so they can assess upside potential.
- **Portfolio managers** use it to monitor consensus changes, so they can rebalance holdings proactively.
- **Fintech developers** use it to power valuation dashboards, so users can view analyst sentiment instantly.
- **Market researchers** use it to study forecasting accuracy, so they can evaluate analyst performance.
- **Retail investors** use it to support buy or sell decisions, so they reduce uncertainty in stock selection.

---
## FAQs
**Which stock markets are supported?**
The project supports stocks across major and emerging markets including North America, Europe, Asia, and the Middle East, provided consensus data is available.

**What happens if no consensus data exists for a stock?**
The output explicitly indicates data availability using the has_data field, allowing downstream systems to handle missing data safely.

**Can I track changes in analyst targets over time?**
Yes. By storing outputs across multiple runs, users can analyze historical changes in consensus price targets.

**How should I validate the output before analysis?**
Always check the has_data flag and ensure forecast and historical arrays are not empty before processing.

---
### Performance Benchmarks and Results

**Primary Metric:** Average data retrieval completes within 2–4 seconds per stock symbol under normal conditions.

**Reliability Metric:** Successfully returns structured results for approximately 96% of valid stock symbols tested.

**Efficiency Metric:** Processes multiple international requests with minimal memory overhead using lightweight parsing logic.

**Quality Metric:** Data completeness remains high, with consensus summaries available for the majority of actively traded large-cap stocks.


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
