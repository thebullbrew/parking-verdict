# The Parking Verdict

![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/parking-verdict/
**Repo:** https://github.com/thebullbrew/parking-verdict

## What it does

Rent out your unused driveway spot or garage — or keep it private? The Parking Verdict prices all three roads honestly over your hold: rent actually collected at real occupancy, minus platform fees, tax on the profit, insurance uplift, wear, expected incident cost, your hassle hours at your own rate, and — the cost nobody counts — the value of keeping the space for yourself and your guests.

It returns a wax-seal verdict — **RENT THE SPOT / RENT THE GARAGE / KEEP IT PRIVATE / CLOSE CALL** — with NPV for both rental roads, a break-even spot-rent solver (binary search for the rent where NPV hits zero), a setup payback, a per-year money anatomy, a spot-rent sensitivity sweep, 4 presets (College-Town Driveway, City Garage Bay, Suburban Extra Bay, Event-District Spot), saveable cases in localStorage, and a copyable summary.

## The method

Collected rent = rent × 12 × occupancy. Tax is charged on profit after deductible costs, not on gross. Each year's net is discounted to today; setup is paid up front. Keep Private is the $0 baseline — it wins whenever renting pays less than your own space is worth to you. Built for homeowners and landlords sitting on dead space near colleges, cities, stadiums and transit — with a plain warning to check zoning, HOA rules, lease/mortgage terms and your insurer first.

Dark aesthetic variation 15 — Iron & Ivory: near-black `#131313`, iron surface `#1C1C1C`, ivory-forward headlines, antique gold `#B49A5B` reserved for numbers and rules, rivet-dot dividers.

## How to run

Open `docs/index.html` in any browser, or serve `docs/` from any static host. Works offline as a PWA after first load. No backend, no accounts, no data leaves the device.
