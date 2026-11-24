# anitala.agricooph.org

Static landing page for **Anitala** (developer info and AgriCOOPh org structure).
Everything is in `index.html`; only Google Fonts loads from outside.

## Deploy to the subdomain

1. **DNS**: at the agricooph.org DNS provider, add a record for `anitala`:
   - static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages): `CNAME anitala -> <host target>`
   - your own server: `A anitala -> <server IP>`
2. **Host**: point the site's root at `sites/anitala/`.
   Example nginx block:
   ```nginx
   server {
     server_name anitala.agricooph.org;
     root /var/www/agricooph/sites/anitala;
     index index.html;
   }
   ```
3. **HTTPS**: enable the host's certificate, or run `certbot --nginx -d anitala.agricooph.org`.

## To fill in
- Executive Director and unit heads in the Organization section (currently role titles only).
- Contact details in the Contact section, if you want an email or phone number shown.
