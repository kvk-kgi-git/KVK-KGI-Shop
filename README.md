# Krish Cart: KVK Shop

A farmer-facing product shop and a staff admin panel for **ICAR - Krishi Vigyan Kendra, Krishnagiri (Tamil Nadu)**.
Seeds, seedlings, livestock and other farm products are listed on the KVK website. Prices and stock are managed by the
responsible discipline (Horticulture, Animal Science and so on) from their phones. Everything runs on free Google services:
**Google Sheets** is the database, **Google Drive** stores the photos and **Apps Script** is the backend.

## What it does

**For farmers (public pages)**
- Four categories: Seeds, Seedlings, Livestock, Other Products, with search and sub-category chips.
- Price (fixed, range, or bulk price), unit and pack contents, stock badge, photo, Tamil name and the contact person.
- One-tap **Call**, **WhatsApp** and a **Send enquiry** form. Works on phones.

**For staff (admin panel)**
- Login with email or phone number and a 6-digit passcode. Forgot passcode works through an emailed OTP.
- Add, edit, hide and delete products, with photo upload (cropped to 800 x 600 in the browser).
- Change price, and record Stock IN / OUT. Every change is logged with the date and the discipline that made it.
- See enquiries for their own products and mark them Called or Closed.
- Staff see only their own products. Admins see everything and can filter by discipline.

**Automatic**
- Enquiry emails go to the contact person (with an optional CC) in a styled HTML layout.
- Limits per mobile number and per day stop spam. A hidden trap field catches bots.

## How the parts fit together

```
 Farmers  ->  site/shop.html, site/shop-products.html  --(GET, POST)-->  Apps Script web app (/exec)  <->  Google Sheet
 Staff    ->  admin-site/index.html (a page on the KVK site) --(POST)-->        (one URL for everything)     Google Drive (photos)
```

The `/exec` address has no pages of its own. Opening it shows `API running!`. The website pages call it in the background.

## Repository layout

| Folder | What it holds | Where it goes |
|---|---|---|
| `apps-script/` | `Code.gs`, `AdminApi.gs`, `Notifications.gs` | A standalone Apps Script project |
| `admin-site/` | `index.html`, the admin panel | A page on the KVK website (published as `shop-kgi.html`) |
| `site/` | `shop.html`, `shop-products.html`, `assets/js/shop-config.js` | The KVK website, using its template |
| `docs/previews/` | Sample renders of the two emails | For reference only |

## Google Sheet

| Tab | Columns |
|---|---|
| **Products** | ProductID, Category, SubCategory, Name, NameTamil, Price, Unit, Stock, MinStock, Variety/Commercial Name, Description, ImageID, ContactID, Featured, Status, LastUpdated, PriceType, PriceTo, BulkQty, BulkPrice, PackQty, PackUnit |
| **Contacts** | ContactID, Name, Designation, Phone, WhatsApp, Email, PIN, Role (Admin or Staff) |
| **StockLog** | Date, ProductID, Type (IN/OUT), Qty, Balance, By, Remarks |
| **PriceLog** | Date, ProductID, OldPrice, NewPrice, By |
| **Enquiries** | Date, ProductID, Name, Phone, Message, ContactID, Status (New, Called, Closed) |

Product IDs use the category prefix: `SD` seeds, `SL` seedlings, `LS` livestock, `OT` other products.

## Setup

1. **Sheet and folder**: create the Sheet with the five tabs and header rows above, and a Drive folder for photos.
2. **Apps Script**: create a standalone project, add the three `.gs` files, and set `SHEET_ID` and `IMAGES_FOLDER_ID` in `Code.gs`.
3. **Contacts**: add each person with a unique email, phone and Role. Type a 6-digit passcode in the PIN column. It is hashed after the person's first login.
4. **Trigger**: run `installTriggers()` once, so editing the Sheet refreshes the shop.
5. **Deploy**: Deploy > New deployment > Web app > Execute as **Me**, Who has access **Anyone**. Copy the `/exec` URL.
6. **Website**: put the URL in `site/assets/js/shop-config.js` (`KVK_SHOP_API`) and in `admin-site/index.html` (`API_URL`). Upload the files.
7. **After any code change**: Deploy > Manage deployments > Edit > **New version**.

## Settings you may want to change

| Setting | File | Meaning |
|---|---|---|
| `REQUIRE_PIN` | `AdminApi.gs` | `true` asks for the passcode. Keep it `true` in real use. |
| `ADMIN_URL` | `AdminApi.gs` | Address of the admin page |
| `MAIL_SENDER_NAME`, `ENQUIRY_CC` | `Notifications.gs` | "From" name on enquiry emails, and an optional CC address |
| `ENQ_SAME_PRODUCT_PER_DAY`, `ENQ_PER_PHONE_PER_DAY`, `ENQ_TOTAL_PER_DAY` | `Notifications.gs` | Daily enquiry limits |
| `CACHE_SECONDS` | `Code.gs` | How long the product list is cached (300 seconds) |

## Security notes

- Every admin action checks a login token on the server. Staff can only change their own products, photos and enquiries.
- Passcodes are stored hashed. Anyone with access to the Sheet could still guess a 6-digit code offline, so **share the Sheet, Drive folder and Apps Script project with as few people as possible**.
- Login attempts are limited per person (5 wrong tries, then a 15-minute wait). Forgot passcode allows 2 OTPs per person per day.
- Public pages show only active products and the contact name, designation and phone number printed on the card.
- **Before pushing to a public repository**: remove the Sheet ID, Drive folder ID, `/exec` URL and the CC email address from the code, or keep the repository private.

## Limits

Free Google accounts allow about 100 emails a day, 6 minutes per script run, and around 30 requests at the same moment.
Product writes are queued with a lock, so two people saving at once never overwrite each other. This is plenty for one KVK.

## Troubleshooting

| Problem | Check |
|---|---|
| The admin page says it cannot reach the server | `API_URL` is the `/exec` address and the latest version is deployed |
| Products do not appear on the shop | Status is Active, `shop-config.js` has the right URL, and the product has a category |
| Photos show "No image" | The Drive folder is shared as "Anyone with the link can view" |
| A change in the code has no effect | Deploy a **new version** |
| A staff member is locked out | Wait 15 minutes, or type a new 6-digit passcode over their PIN cell |

## Credits

Built for **ICAR - Krishi Vigyan Kendra, Krishnagiri**.
Developed by **DiNeSh KuMaR**.

&copy; ICAR - KVK Krishnagiri. All rights reserved.
