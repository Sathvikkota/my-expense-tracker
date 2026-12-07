# My Expense Tracker (Free)

A mobile-first expense tracker built with HTML, CSS and JavaScript.

## Features
- Add expenses and income with a date picker (defaults to today)
- Quick Today and Yesterday date buttons
- Custom categories and subcategories managed inside the app
- Custom payment methods
- Monthly budget and dashboard totals
- Transaction history, filters, edit and delete
- Monthly category and daily charts
- CSV export and JSON backup/restore
- Light/dark theme
- PWA installation and basic offline caching

## Run locally
Open `index.html` in a browser. For PWA installation and service-worker/offline support, serve the folder over HTTPS or localhost.

## Free Android installation using GitHub Pages
1. Create a free GitHub account (if you don't already have one).
2. Create a new **public** repository, e.g. `my-expense-tracker`.
3. Upload all files and folders from this project (keep the folder structure).
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL shown there in Chrome on Android.
7. In Chrome, open the menu (⋮) and choose **Install app** or **Add to Home screen**.

## Data and privacy
Transactions, categories, payment methods and budget are saved in LocalStorage in the browser on the device. This project does not send your financial data to a server. Data is not synchronized between devices. Use Settings → Backup & restore regularly. Do not clear Chrome site data unless you have a backup.

## Note about charts
Chart.js is loaded from jsDelivr. The rest of the app works without it, but charts require an internet connection at least when loading the library. The service worker caches the app shell; it does not bundle Chart.js locally.
