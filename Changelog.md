# Changelog for v0.9.5.x Generation

Since the last [official release](https://wordpress.org/plugins/w3-total-cache/) of W3 Total Cache (v0.9.5.2), the following new features, bug fixes, and updates have been applied to this repository's [v0.9.5.x](https://github.com/szepeviktor/w3-total-cache-fixed/tree/v0.9.5.x) branch, which has its base already synced to v0.9.5.2:

Type | More Information |
:--- | --- |
:cyclone: New Feature | [Dashboard Widget For Flushing Individual User-Inputted URLs](https://github.com/szepeviktor/w3-total-cache-fixed/commit/f098003e8e4b4a3dbc2504b8a47b62205d5f6b9b)<br>:wrench: [+ **Extra: #PR335** - Adds Missing Nonce check](https://github.com/szepeviktor/w3-total-cache-fixed/pull/335) |
:beetle: Bug Fix | [Gzipped Cached Pages Are Not Decoded Correctly -- PHP 5.3.x Specific](https://github.com/szepeviktor/w3-total-cache-fixed/pull/313) |
:beetle: Bug Fix | [_{uploads_dir}_ Placeholder & Full URLS Issue In CDN Custom Files Field](https://github.com/szepeviktor/w3-total-cache-fixed/pull/316) |
:diamond_shape_with_a_dot_inside: Update | [CSSTidy Updated to v1.5.5 With New Options - Requires PHP 5.4+](https://github.com/szepeviktor/w3-total-cache-fixed/pull/317) |
:cyclone: New Feature | [Google PageSpeed Widget - Key Restriction Field Added](https://github.com/szepeviktor/w3-total-cache-fixed/pull/318) |
:cyclone: New Feature | [Page Cache - Added 4 New "_Never Cache ..._" Fields](https://github.com/szepeviktor/w3-total-cache-fixed/pull/319)<br>:wrench: [+ **Extra: #PR320** - Adds Missing Check for Page & Post Type](https://github.com/szepeviktor/w3-total-cache-fixed/pull/320) |
:beetle: Bug Fix | [Admin Image URLs Malformed For Must-Use Plugins (mu-plugins)](https://github.com/szepeviktor/w3-total-cache-fixed/pull/322) |
:cyclone: New Feature | [WP-CLI - Prime the Page Cache (Cache Preload)](https://github.com/szepeviktor/w3-total-cache-fixed/pull/324) |
:beetle: Bug Fix | [Flushing Not Working Consistently For Post Changes](https://github.com/szepeviktor/w3-total-cache-fixed/pull/331) |
:diamond_shape_with_a_dot_inside: Update | [Amazon Web Services (AWS) Signature v4 Support & New Locations](https://github.com/szepeviktor/w3-total-cache-fixed/pull/332) |
:beetle: Bug Fix | [Save Cloudflare Settings - SSL Update Failure](https://github.com/szepeviktor/w3-total-cache-fixed/pull/334) |
:cyclone: New Feature | [Rewrite URLs via _wp_..._attachment_for_js()_ filter when CDN is Enabled](https://github.com/szepeviktor/w3-total-cache-fixed/pull/336)<br>:wrench: [+ **Extra: #PR350** - Checkbox to Use CDN URLs for Media Library](https://github.com/szepeviktor/w3-total-cache-fixed/pull/350) |
:beetle: Bug Fix | [Malformed HTML in Generated Item UIs (Admin Pages)](https://github.com/szepeviktor/w3-total-cache-fixed/pull/343) |
:cyclone: New Feature | ["Security Headers" Section Added to Browser Cache](https://github.com/szepeviktor/w3-total-cache-fixed/pull/344)<br>:wrench: [+ **Extra: #PR363** - Adds Default Values to CSP (Security Headers)](https://github.com/szepeviktor/w3-total-cache-fixed/pull/363)<br>:wrench: [+ **Extra: #PR377** - Important Change - Session Cookies](https://github.com/szepeviktor/w3-total-cache-fixed/pull/377) |
:beetle: Bug Fix | [W3TC is Collecting Tracking Usage At All Times](https://github.com/szepeviktor/w3-total-cache-fixed/pull/349) :fire: |
:beetle: Bug Fix | [Additional Home URLs (set in Page Cache) not Purging](https://github.com/szepeviktor/w3-total-cache-fixed/pull/357) |
:beetle: Bug Fix | [Configuration Bug -- Redis/Memcached Server Entries](https://github.com/szepeviktor/w3-total-cache-fixed/pull/367) |
:beetle: Bug Fix | [Fix For Undefined Variable "is_amp_endpoint"](https://github.com/szepeviktor/w3-total-cache-fixed/pull/370) |
:beetle: Bug Fix | [Fix for the _"Trying to Get Property of Non-Object"_ Message](https://github.com/szepeviktor/w3-total-cache-fixed/pull/376) |
