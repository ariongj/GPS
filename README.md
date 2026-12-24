# Fleet GPS: website concept

A ready-to-brand website for a company that sells vehicle tracking. It is one self-contained file, `index.html`, with no build step. "Fleet GPS" is a neutral placeholder name.

**Live demo:** https://ariongj.github.io/GPS/

## Make it yours

| What | Where in `index.html` |
| --- | --- |
| Company name | `SITE.name`, at the top of the script |
| Prices and currency | `SITE.monthly`, `SITE.tracker`, `SITE.currency` |
| Main colour, including maps and charts | `--blue-rgb`, at the top of the styles |
| Logo | the `<svg>` inside `.logo` in the header, and the `icon` link in the head |
| English text | the page itself |
| Albanian text | the `SQ` and `DYN.sq` lists; each `SQ` key must match the English text exactly |
| Link preview | `og.png`, and the `og:image` address in the head |

## Showing it to a buyer

Near the end of the page, "Your name. Your colour." rebrands the whole site live and copies a link that opens it that way. You can also write the link yourself:

`https://ariongj.github.io/GPS/?name=Dardania+Transport&color=0b7a4b&lang=sq`

`color` is a six-digit hex colour, and `lang` is `en` or `sq`. Pale colours are darkened a little so text stays readable. The link changes only what that visitor sees.

## Before a real launch

- Set `SITE.customise` to `false` to remove the rebranding section.
- Turn on the demo request form: create a free access key at https://web3forms.com with the email that should receive requests, and paste it into `SITE.formKey`. The key is meant to be public; your address stays off the page. Until then the form checks the address and says nothing was sent. Each request includes the visitor's email and language, plus the fleet size and company name if they entered them.
- Vehicles, prices, scores, specifications and service promises (trial, storage, data location) are examples. Replace them with real ones.
- Remove the "Website concept" line in the footer.
- Have a native speaker check the Albanian text.

## What is in it

- **Live map:** six simulated vehicles drive around Prishtina. Select one and the map follows it. The list filters by moving and stopped.
- **Features:** route replay, live alerts, a geofence you can drag and resize, driver scores, idle-time comparison, and data samples for REST, webhooks, CSV, MQTT, NMEA and email.
- **How GPS works:** a scroll story. Circles from three satellites close in on a van, the map drops to street level to show the 1.5 m accuracy to scale, then returns to the live fleet.
- **Tracker:** a 3D device that comes apart into five layers as you scroll, with each layer explained. Drag to turn it.
- **Phone app:** a working mockup with four screens: the live fleet, lock-screen alerts, a customer's live ETA, and driver check-in.
- **Pricing:** two plans and a calculator that shows the fleet as dots and compares monthly with a 3-year plan.
- **Also:** animated setup steps, FAQ, and a demo request form above a road where the fleet drives by.
- **Background:** turning globes, satellites and location pings that move with the scroll, plus a clickable route down the right edge on wide screens.
- **Languages:** English and Albanian, with a switch in the header. Browsers set to Albanian open in Albanian.

It works from 320 px phones to wide desktops, by keyboard, and with reduced motion. With reduced motion, or on very short screens, the scroll stories become a still picture with the full text beside it.

## Speed

The city map, markers and globes are drawn once and reused. If a device stays under about 33 frames per second for a couple of seconds, the page switches itself to a lighter mode (fewer pixels, no blurred glass) until it is reloaded.

## Deploying

Every push to `main` publishes the site through `.github/workflows/pages.yml`, which copies it to the `gh-pages` branch served by GitHub Pages. To host it elsewhere, upload `index.html` and `og.png`.
