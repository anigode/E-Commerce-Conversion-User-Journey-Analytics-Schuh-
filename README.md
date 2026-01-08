# E-Commerce-Conversion-User-Journey-Analytics (Schuh)
# Table of Contents
- Business Problem
- Objective
- Introduction
- Installation
- Usage
- Data
- Analysis
- Evaluation
- Libraries
- Tools

# Business Problem
Schuh’s digital marketing and e-commerce teams require deep insight into:
- How users behave across devices and traffic sources
- Where customers drop out in the purchase journey
- Which channels and devices drive the highest conversion
- Daily fluctuations in conversion performance

# Objective
- Analyze user behavior across devices and traffic sources
- Evaluate bounce rate and conversion rate performance
- Identify friction points in the customer funnel
- Build interactive Looker / Power BI dashboards for business stakeholders

# Introduction
This project analyzes multi-channel e-commerce event data to evaluate conversion performance across devices, sources, and time. It leverages interactive dashboards to visualize session behavior, funnel drop-off, bounce rate, and daily conversion trends, enabling commercial teams to optimize marketing spend and UX strategy.

# Installation
- Open the provided Power BI / Looker Studio files
- Connect to the processed event-level dataset
- Ensure all slicers (device, source, date) are active

# Usage
- Filter dashboards by:
  - Device: Desktop, Mobile, Tablet
  - Source: Direct, Organic, Paid, Referral, Email
  - Date range
- Monitor:
  - Funnel conversion
  - Bounce rate by channel
  - Conversion trends over time

# Data
Key fields used:
- Date
- Device
- Source
- Session ID
- Event Type (product_view, add_to_cart, purchase, abandonment, landing_page)
- Conversion Flag

# Analysis
- Event frequency by type
- Funnel analysis: product_view → add_to_cart → purchase
- Bounce rate comparison by acquisition source
- Conversion rate by device category
- Daily conversion trend analysis

# Evaluation
KPIs tracked:
- Total sessions
- Conversion rate
- Bounce rate
- Funnel drop-off percentage
- Conversion performance by device and source

# Libraries 
- pandas
- numpy
  
# Tools
- Power BI
- Looker Studio
- Jupyter Notebook
- Git & GitHub

