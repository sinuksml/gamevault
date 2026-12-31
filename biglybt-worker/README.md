# GameVault BiglyBT gateway

Deploy `worker.js` as a Cloudflare Worker. Configure this as an encrypted Worker secret:

- `UPSTREAM_URL`: the HTTP BiglyBT address using a Cloudflare-supported external port, for example `http://your-ddns-name:8080/`.
- `COOKIE_SECRET`: at least 32 random characters used to encrypt the browser login session.

Configure the router with external TCP port `8080` forwarding to the Shield's port `9093`. Do not put the public IP, username, password, or cookie secret in this repository.

After deployment, paste the resulting `https://...workers.dev` URL into GameVault Settings under BiglyBT. The browser displays its native Basic Authentication prompt and can remember the BiglyBT login using the browser/password manager.

## Git deployment

Connect the `sinuksml/gamevault` repository to the existing `gamevault-biglybt` Worker with:

- Production branch: `main`
- Root directory: `biglybt-worker`
- Build command: blank
- Deploy command: `npx wrangler deploy`

The `UPSTREAM_URL` and `COOKIE_SECRET` runtime secrets remain configured in Cloudflare and are not stored in GitHub.

## Torrent search

"Search torrents" in the dashboard queries the Internet Archive from the browser and only lists items marked public domain or openly licensed. "Add to BiglyBT" sends the item's official `.torrent` address to BiglyBT, which downloads it itself.
