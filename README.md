# Global Business Client Hunter

Find nearby businesses that list no website in OpenStreetMap, then check each
one by hand before writing to anyone.

Pick a country/city and a business type (or auto-scan every type). The page
geocodes the place with Nominatim, asks the Overpass API for that category, and
keeps only the records with no `website` tag. Each result links to a Google Maps
search for a manual look. The saved list lives in the browser only, and exports
to CSV.

## What it does not do

- It does not scrape Google Maps, bypass logins, or send any message.
- "No website listed" is not proof a business has no website. Verify first.
- The lead score is a screening estimate, not a prediction.
- Data comes from OpenStreetMap contributors; coverage varies by country.

Use contact details responsibly and follow local anti-spam and privacy rules.

## Running it

Open `index.html`. Nothing to install, no API key, no build step.

## Hosting

Static. Deployed on Vercel; `vercel.json` allows the two map APIs the page calls
in its `connect-src`, which it needs to search at all.
