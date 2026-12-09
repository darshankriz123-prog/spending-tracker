# Spending Tracker

Spending Tracker is a simple, self-contained budgeting website for recording daily spending in Indian rupees. Set a daily and monthly budget, see daily underspending or overspending carry forward, review monthly forecasts and surplus history, and add multiple off-the-books expenses for each month. A total saved figure summarizes the net surplus across months with spending data.

## Use

Open `index.html` in a modern browser, or visit the deployed GitHub Pages site. On mobile, tap **Install app** on the page. The app includes a web app manifest, home-screen icons, and a service worker for offline opening after the first visit. On Android, use the browser menu and choose **Install app** or **Add to Home screen**. On iPhone or iPad, open the site in Safari, tap **Share**, then **Add to Home Screen**. The app shell also caches for offline opening after its first visit. No install or build step is needed.

## Data and privacy

Spending Tracker stores entries in the browser's local storage on the device where it is used. Each visitor has a separate local record; entries are not uploaded, synced, or shared between visitors. Clearing browser storage or switching browsers/devices can remove or make those entries unavailable.

## Hosting

The included GitHub Actions workflow publishes this static site to GitHub Pages whenever a commit is pushed to `main`. In the repository settings, set Pages' build and deployment source to **GitHub Actions** if it is not already selected.



