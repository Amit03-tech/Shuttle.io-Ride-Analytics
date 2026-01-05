# Shuttle.io – Ride Bookings Analysis (Power BI)

## Overview
This project is a Power BI dashboard built to analyze ride booking data for **Shuttle.io**, a fictional company providing shuttle and ride services.  
The dashboard focuses on understanding booking trends, revenue performance, cancellations, and overall service efficiency.

The idea behind this project was to simulate a real-world business scenario and design a dashboard that could actually be used by operations and business teams for decision-making.

---

## Dashboard Structure

### Screen 1: Booking & Operations Summary

The first screen gives a high-level view of how the platform is performing from a booking and operations perspective.

**Key metrics displayed using card visuals:**
- Total completed bookings till date
- Cancellation rate
- Average ride distance
- Average arrival time taken

These metrics help quickly assess platform usage, reliability, and service efficiency.

To understand demand patterns:
- A **line chart** shows booking volume across days of the week to identify peak and low-demand days.
- A **bar chart** shows booking volume across time intervals to highlight peak travel hours.

Operational insights included:
- A **stacked bar chart** showing booking volume by vehicle type, helping understand which vehicle categories are most used.
- A **payment distribution chart** to track customer payment preferences.

---

### Screen 2: Revenue & Cancellation Insights

The second screen focuses on revenue performance and cancellation behavior.

**Revenue and experience metrics include:**
- Total revenue
- Average revenue per ride
- Revenue lost due to cancellations
- Average rider rating

To better understand pricing and trip patterns:
- Booking volume is shown by ride distance ranges.
- Average rate per kilometer is calculated for car rides to evaluate pricing efficiency.

Cancellation analysis includes:
- Distribution of cancellations between drivers and customers
- Breakdown of cancellation reasons
- Customer cancellations based on arrival time ranges, highlighting the impact of delays on user behavior

---

## Business Questions Addressed

This dashboard helps answer key business questions such as:
- When are the peak travel days and time slots?
- Which vehicle types contribute most to booking volume?
- How much revenue is lost due to cancellations?
- Are customers cancelling more due to delays?
- How does ride distance impact revenue and pricing?

---

## Value to the Business

From a business perspective, this dashboard can help:
- Identify peak demand periods for better fleet and driver planning
- Reduce cancellation rates by understanding root causes
- Improve service quality by monitoring arrival times and ratings
- Track revenue performance and leakage
- Support data-driven operational and pricing decisions

---

## Tools & Skills Used
- Power BI Desktop
- DAX for measures and calculations
- Power Query for data transformation
- Data modeling and visualization

---

## Project Notes
- Built using **Power BI Project (.PBIP)** format for better version control
- Dataset is not included as this is a simulated business scenario
- Dashboard screenshots are available in the `screenshots/` folder

---

## Purpose
This project is part of my Power BI portfolio and is intended to demonstrate:
- Business-focused dashboard design
- Analytical thinking
- Practical use of Power BI in a real-world style scenario
