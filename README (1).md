# Customer Churn Analysis

An interactive, responsive customer churn dashboard built with HTML, CSS and JavaScript. It is designed to be hosted directly on **GitHub Pages**.

## Files
- `index.html` – dashboard structure
- `style.css` – responsive design and styling
- `script.js` – data loading, calculations, charts, filters and insights
- `data.csv` – generated sample customer dataset

## Run locally
Keep all four files in the same folder. Because the dashboard loads `data.csv` with `fetch()`, run it using a local web server (for example, VS Code Live Server) rather than opening `index.html` directly.

## Host on GitHub Pages
1. Create a new GitHub repository (for example, `customer-churn-analysis`).
2. Upload all four files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for deployment and open the published Pages URL.

## Analysis included
- Total customers, churned customers and churn rate
- Average monthly usage
- Churn by subscription plan
- Engagement-level distribution
- Usage comparison between retained and churned customers
- Churn among customers with different support-ticket counts
- Searchable customer table and plan filter
- Retention recommendations based on the displayed sample

## Important
The included CSV is generated sample data for demonstration. Replace it with your own anonymized customer dataset using the same column names:
`customer_id, plan, monthly_usage, login_days, support_tickets, status`

Accepted status values: `Active` and `Churned`.

Charts use Chart.js from a CDN, so an internet connection is required when viewing the dashboard.
