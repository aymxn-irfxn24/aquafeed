# Creature Feed

Creature Feed is a browser-based smart creature feeding game and feeder dashboard with interactive 3D creature previews, inventory tracking, and optional MQTT controls for an ESP32 feeder.

## Run locally

Open `index.html` in a modern browser. Three.js and MQTT.js are loaded from public CDNs, so 3D previews and MQTT controls need an internet connection.

## Publish with GitHub Pages

The `main` branch deploys automatically with GitHub Actions. The default Pages URL is:

https://aymxn-irfxn24.github.io/aquafeed/

The custom domain is `creaturefeed.com`. Configure its DNS with your domain registrar to point to GitHub Pages:

- Add A records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
- Add a CNAME record for `www` to `aymxn-irfxn24.github.io`.

GitHub Pages will provision HTTPS after DNS has propagated.
