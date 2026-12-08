# crm-chromium-pack

Hosts the Chromium build the CRM downloads at run time to print contract PDFs
(`@sparticuz/chromium-min`). Keeping it out of the app's functions keeps each
Vercel deployment small.

Each release holds `chromium-v<version>-pack.x64.tar`, an unchanged copy of the
file of the same name from https://github.com/Sparticuz/chromium/releases.

When the CRM upgrades `@sparticuz/chromium-min`, add a release here with the
matching version and update the URL in the CRM.
