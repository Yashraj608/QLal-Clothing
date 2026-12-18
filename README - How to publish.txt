Q.LAL CUSTOMS - WEBSITE PACKAGE
AF4711 E-Commerce & MIS, Group Final Project, Milestone 2
Team: Fayaz Illahi (2347282), Keertan Lal (2347179), Saniya Suresh (234798), Pankaj Chetan (2347194)


WHAT IS IN THIS FOLDER
----------------------
website/index.html
    The COMPLETE website in one file. All pictures, the shop (13 products),
    cart, test checkout, FAQs, policies, contact and the Business & MIS page
    are inside this one file. Nothing else is needed to publish it.

product-photos/
    One picture per product, named by SKU (for example QL-TEE-NAME.jpg).
    Use these if you build the shop again in WordPress or another platform.

design-gallery/
    Extra sample design pictures (Fayaz, Keertan, Pankaj, Saniya designs).

logo/
    QLAL_logo.jpg (full logo) and QLAL_icon.png (small T-shirt icon).

wordpress-woocommerce/qlal_products_woocommerce.csv
    All 13 products with SKU, name, price and descriptions.
    In WordPress + WooCommerce: Products > Import > upload this file,
    then add each product's picture from the product-photos folder.


HOW TO PUBLISH THE WEBSITE (pick ONE)
-------------------------------------
Option A - InfinityFree (our account: qlalcustoms.free.nf)
  1. InfinityFree > Hosting Accounts > Manage > File Manager
     (if File Manager does not open, use FileZilla with the details on the
     "FTP Details" page, port 21).
  2. Open the folder "htdocs".
  3. Delete any old file there (for example index2.html).
  4. Upload website/index.html into htdocs. Keep the name exactly "index.html".
  5. Open http://qlalcustoms.free.nf  (a new domain can take up to 72 hours).

Option B - Any other free static host (Netlify, GitHub Pages, etc.)
  Upload the "website" folder (or just index.html). The site is plain HTML,
  so it works on any host that serves static files.

Option C - WordPress.com free site (qlalcustoms.wordpress.com)
  The free plan cannot run WooCommerce and cannot upload index.html.
  Build the pages by hand: use product-photos for pictures, the CSV for
  names, prices and descriptions, and add an "Order on WhatsApp" button
  linking to https://wa.me/923003502210 on each product.


AFTER PUBLISHING - CHECK
------------------------
- Open the link on a phone, NOT logged in to anything.
- Click Shop > Personalise > Add to cart > Place test order.
- Check every menu link.


CONTACT AND LINKS
-----------------
WhatsApp: 0300 3502210
Instagram: https://www.instagram.com/q.lal9
Claude version of the site (owner must set Share > "Anyone with the link"):
https://claude.ai/artifact/WczK4JNvSy9dpLDDwmGGew


IMPORTANT NOTES FOR HONEST SUBMISSION
-------------------------------------
- Orders on the site are TEST orders only. No payment is taken and no card
  details are ever asked for.
- Product pictures are sample design visuals made for our team, not photos
  of customer orders. The site says this on its Business & MIS page.
- Prices, costs and delivery times are planning estimates.
- The site and its texts were built with help from an AI assistant (Claude)
  and checked by the team. This is stated on the site.
- The logo was designed for us by a friend of the team, with permission.
