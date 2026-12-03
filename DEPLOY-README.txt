NOTHING PRODUCTIONS - STATIC SITE CLONE
Works without Squarespace. All pages, photos, and audio are local files.

DEPLOY (Netlify):
1. netlify.com > Add new site > Deploy manually > drag this whole folder in.
2. Site settings > Domain management > add nothingproductions.xyz, follow the DNS instructions (or keep DNS where it is and point an A/CNAME record at Netlify).
3. Free SSL issues automatically once the domain verifies.

CONTACT FORM:
- The form is wired for Netlify Forms (form name: "contact").
- After deploy: Netlify dashboard > Forms > confirm "contact" appears.
- Submissions show in the Netlify dashboard; email notification is off by default - turn it on in Forms > Settings if wanted.

AUDIO:
- 7 tracks per page play from local files in assets/misc/. No external service.

FONTS:
- futura-pt loads from Typekit only when served from nothingproductions.xyz with an active Adobe Fonts kit. Otherwise the site falls back to Futura (built into Mac) / Century Gothic.
- If Typekit is dead on deploy day, the site still works - it just uses local Futura.

BEFORE THE SQUARESPACE SUBSCRIPTION EXPIRES:
1. Check where nothingproductions.xyz is registered (Squarespace Settings > Domains). If Squarespace holds it, transfer/renew it at a registrar you own (e.g. Cloudflare, Porkbun) - do this first; a lapsed domain can be taken by anyone.
2. Export any form submissions you want (Squarespace Settings > Forms or the relevant page) - they are not recoverable after expiry.

PAGES: index.html (cover) / new-index.html (main) / new-index-1 (instruments + amps) / new-index-2 (microphones) / outboard-gear-index / software-index / olivia-index.
Instagram embeds (Loud Like Livi) load from instagram.com and need internet, like the original.

SEO (added 2026-12-02):
- LocalBusiness + MusicRecording JSON-LD schema on all pages (tracks credited to Dave Eastman as producer).
- robots.txt + sitemap.xml included; llms.txt included.
- Open Graph / Twitter image tags use absolute URLs now.
- After deploy: submit sitemap.xml in Google Search Console (search.google.com/search-console) to finish setup.
- FAQ schema and other content-level SEO live in the separate v2 test build, not this faithful clone.
