# GHUB — Fleet & Equipment Maintenance Hub

**GHUB** is a mobile-friendly web application built for **Groundhog Landscape Management** to track fleet inventory, monitor equipment status, log routine maintenance, report breakdowns, and manage open service alerts across Trucks, Mowers, Small Equipment, and Trailers & Spray equipment.

## Features

* **PIN-Based Sign-In & Role Permissions**
  * **Owner / Admin:** Full access to view inventory, log service, report/resolve issues, add new equipment, edit existing equipment records, and view the **Alerts** tab.
  * **Leader:** View inventory, log service, report/resolve issues, add new equipment, and monitor the **Alerts** tab.
  * **Worker:** View inventory, log service, report/resolve issues, and add new equipment.
  * **Crew (Limited Access):** View inventory and equipment history, check down equipment, and **Report Issue** only (no service logging, alert clearing, editing, or adding).
* **Home Dashboard**
  * Quick stats for **Total Fleet**, **Down / Issues**, and **Service Alerts**.
  * One-tap navigation tiles to **Fleet**, **Down**, **Report Issue**, **+ Add Equipment**, and **Alerts** (based on user permissions).
  * Clicking the top-left **GHUB** logo returns to the Home screen from anywhere in the app.
* **Fleet List & Equipment Detail Views**
  * Filter equipment by **Category** (`Trucks`, `Mowers`, `Small Equipment`, `Trailers & Spray`) and **Assigned Crew**.
  * **Clock In / View** detail page for every asset showing status badges, Asset #, Make/Model, VIN/Serial #, current meter reading, open alerts, and filtered service/issue history.
* **Down Equipment & Alerts Management**
  * Dedicated **Down** tab highlighting `Out of Service` and `Needs Attention Soon` equipment.
  * **Alerts** tab listing overdue/upcoming oil-interval alerts, open issues, and recent maintenance logs.
  * **Mark Solved** workflow that captures the date solved, current mileage/hours, and optional repair notes—automatically logging the resolution into maintenance records and restoring the asset to `Active`.
* **Service & Issue Logging**
  * Free-text **Service Performed** entries, issue severity selection (`Routine`, `Needs Attention Soon`, `Out of Service`), notes/parts used, and optional photo upload (saved to Google Drive).
* **Add & Edit Equipment**
  * Category-aware intake form for **Vehicles/Trucks** (Year/Make/Model, VIN, Initial Mileage, Purchase Date) and **Equipment/Trailers** (Brand, Model, optional Serial/VIN, optional Machine Hours, Purchase Date), plus an optional editable **Asset #**.
* **Security & Mobile UX**
  * Personalized `"Hi, [User]!"` header greeting.
  * Real-time **30-minute inactivity auto-lock** countdown timer that resets on user interaction.
  * Responsive mobile-first layout with **Auto / Light / Dark** theme toggle and iOS/Android Home Screen icon support (`icon-180.png`).
  * Offline-friendly caching in `localStorage` if a live sync is interrupted.

## Architecture

* **Frontend:** Single-file static web app (`index.html`) hosted on **GitHub Pages**.
* **Backend & Database:** **Google Sheets** database exposed via a **Google Apps Script** web app (`Code.gs`).
  * `GET` requests use JSONP (`action=init`) to avoid cross-origin blocking on mobile browsers.
  * `POST` requests handle logging services/issues, resolving alerts, adding new equipment (`action=addEquipment`), and editing existing assets (`action=editEquipment`).
* **Photo Storage:** Uploaded service/issue photos are stored in **Google Drive** via Apps Script and linked back into the sheet logs.

## Repository Files

* `index.html` — Complete GHUB frontend (HTML, CSS, and JavaScript).
* `icon-180.png` — `180×180` PNG app icon for bookmarks and mobile **Add to Home Screen**.

## Deployment

1. Push `index.html` and `icon-180.png` to the `main` branch of this repository.
2. Enable **GitHub Pages** under **Settings → Pages** (serving from `main` / root).
3. *(Optional)* Point a custom subdomain (such as `ghub.groundhoglandscapes.com`) via a `CNAME` DNS record targeting `jmichelini22.github.io`, set it under **Settings → Pages → Custom domain**, and enable **Enforce HTTPS**.
4. Ensure the linked **Google Apps Script** web app is deployed with access allowing the frontend to read/write the connected Google Sheet.

## Configuration Notes

* Keep personal names, active PINs, and sensitive business records out of public commits whenever possible.
* User access levels and PIN mappings are managed in `LOCAL_USERS` inside `index.html` (and validated server-side in Apps Script where configured).
