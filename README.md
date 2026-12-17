# NetLearn Analytics: Internet Facilities and Online Learning Experience

A lightweight academic web application that examines whether students' self-reported internet facilities are associated with their online learning experience, interaction, performance, and satisfaction.

## Problem statement

Internet connectivity varies across users, households, and geographic locations, creating uneven conditions for digital education. This project investigates whether perceived connectivity quality is associated with differences in students' online learning experiences and levels of classroom participation.

Because the source survey captures connectivity through an ordinal internet-facility rating—rather than objective telemetry such as download/upload speeds (in Mbps), latency, or a dedicated network-interruption frequency metric—this analysis treats perceived facility quality as a proxy for everyday connection reliability and evaluates how it relates to engagement, perceived learning effectiveness, and participation barriers.

## Technology stack

- **Frontend:** HTML5, CSS3, and vanilla JavaScript (locally vendored Chart.js `4.5.1` UMD build under the MIT license)
- **Backend:** Python 3.11+ and Flask
- **Data processing & statistics:** NumPy and Pandas
- **PDF generation:** ReportLab
- **Data format & storage:** CSV files, in-memory processing (no database, no persistent upload retention)
- **Deployment:** Localhost (`127.0.0.1:5000`) or Vercel (`https://netlearn-analytics.vercel.app`)

## Project structure

```text
MDM/
├── app.py
├── statistics_engine.py
├── pdf_report.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   ├── app.js
│   ├── favicon.svg
│   └── vendor/chartjs/
│       ├── chart.umd.min.js
│       └── LICENSE.md
├── data/
│   ├── .gitkeep
│   └── ONLINE EDUCATION SYSTEM REVIEW.csv
├── samples/
│   ├── 01_strong_positive_connectivity.csv
│   ├── 02_network_interruptions.csv
│   ├── 03_rural_mobile_learning.csv
│   ├── 04_mixed_learning_factors.csv
│   └── 05_missing_values_practice.csv
├── docs/
│   └── dataset_notes.md
└── tests/
    ├── __init__.py
    ├── test_api.py
    └── test_statistics.py
