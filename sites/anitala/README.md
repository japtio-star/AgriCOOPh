# Anitala landing page

Static landing page for **Anitala**: features, developer info and org structure.
Everything is in `index.html`; only Google Fonts loads from outside.

## Deploy to a subdomain

1. **DNS**: at your domain's DNS provider, add a record for `anitala`:
   - static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages): `CNAME anitala -> <host target>`
   - your own server: `A anitala -> <server IP>`
2. **Host**: point the site's root at this folder.
   Example nginx block:
   ```nginx
   server {
     server_name anitala.<your-domain>;
     root /var/www/anitala;
     index index.html;
   }
   ```
3. **HTTPS**: enable the host's certificate, or run `certbot --nginx -d anitala.<your-domain>`.

## To fill in
- Developer name and website in the Developer section.
- Names for the Organization chart (currently role titles only).
