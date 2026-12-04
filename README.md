Automated E-Commerce Pre-Order & Capacity Control System

Note: The live user interface is written in Traditional Chinese for local retail customers in Taiwan. This README provides an English overview of the system architecture, operational logic, and business impact.

📌 Project Overview

During peak seasonal sales, manual order intake via phone or messaging apps often leads to overbooking, data-entry errors, and time-consuming reconciliation.

This project is a lightweight, zero-cost web application built to automate the end-to-end pre-order workflow—from customer submission and real-time capacity validation to automated database logging and confirmation emails.

## 🌐 Live Demo
* **Web Storefront:** [2026 Mid-Autumn Pre-Order Platform](https://yingchiulin.github.io/2026HomeDelivery/)
* *Note: The interface is in Traditional Chinese for local customers. The 2026 seasonal campaign has concluded and its data is archived—feel free to test the ordering flow and validation logic safely in demo mode.*

🚀 Key Features & Operational Logic

Real-Time Production Capacity Control: Dynamically tracks daily order volumes and enforces production caps to prevent overbooking and ensure fulfillment feasibility.

Built-in Error-Proofing (Poka-Yoke): Implements automated front-end validation for shipping zones, delivery dates, and required customer fields to eliminate incomplete or invalid orders before submission.

End-to-End Workflow Automation: Seamlessly connects the web storefront to a centralized spreadsheet database, automatically logging structured order records and triggering instant confirmation emails to customers.

Responsive & Accessible UI: Designed for mobile-first usability, allowing customers to complete orders quickly without requiring account registration.

🛠️ Tech Stack & Architecture

Frontend: HTML5, CSS3, JavaScript (Hosted on GitHub Pages)

Backend & Automation: Google Apps Script (Serverless API endpoint handling form submissions, validation, and email triggers)

Database & Operations Dashboard: Google Sheets (Real-time order tracking, inventory/capacity calculation, and fulfillment management)

💡 Business Impact

Zero Infrastructure Cost: Achieved full e-commerce pre-order functionality using serverless, free-tier cloud tools.

Eliminated Manual Errors: Standardized customer data intake and automated order reconciliation, significantly reducing administrative overhead during peak fulfillment periods.

Scalable & Maintainable: Decoupled capacity rules from the core codebase, allowing non-technical staff to adjust daily limits directly within Google Sheets.

📬 Contact

YingChiu (Molly) Lin

Operations & Intellectual Property Professional

Email: cm091133@gmail.com
