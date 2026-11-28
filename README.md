# My Khata

Khata book with Accounts, Inventory, Profit, Finance and **Online** (OLX-style listings, pickup only, no delivery).

## Online
- Tab **Online**: grid of products (image link, price, name). Tap a product for qty, **Order** (WhatsApp message to the seller), Call, Report.
- **List a product**: Settings > Online > List a product (or the + button in the tab). Can be filled from your Inventory. Needs an image link (https), price and WhatsApp number. Pick a card color.
- **My listings**: Settings > Online > My listings. Delete from the product sheet.
- Uses the same server functions and admin review as before (`list_ads`, `my_ads`, `submit_ad`, `vote_ad`, `delete_my_ad`), so no database change is needed.
  Price is saved in `comment`, image link in `link`, the rest in `detail` as `[[wa:..]] [[q:..]] [[c:..]]`.
- Admin page (`admin.html`) > Online approves or rejects listings.

## Sales section
- Accounts screen has one button: **Add Member** (no New Sale / New Account buttons there). New Sale is inside the Sales tab.
- **Sales** has two views: **Bills** and **Products**.
  - Bills: each bill shows only `Bill #N` with date and time. The calendar button next to search opens a month calendar (dot = bills on that day). Tap a day to scroll to that day's bills (nearest day if none). "Filter by date & time range" inside the popup keeps From/To date and time.
  - Products: every product sold, quantity, amount and last sale. Tap one to see when and how much was sold (today / this month / all time, profit, day-by-day list). The calendar here filters to that day.
- **+ New Sale**: search and tap products (quantity + price popup). A round counter drops from the top for 3 seconds every time an item is selected or removed. Buttons **Next** and **Cancel** sit at the bottom and scroll with the page.
  - **Next**: bill table (bottom borders only), Normal / Member switch, member picker, discount %, then **Save** or **Save & Print**. Only these count the sale (stock, cash, profit).
  - **Cancel**: nothing is counted. Items stay as a **Draft bill** at the top of Sales.
- **Settings > Business > Bill & Discount**: member discount %, normal discount %, print paper (80 mm / 58 mm / A4). The % can still be changed on one bill.
- Discount is shared across the items, so profit and cash use the discounted price. Bill and print show Subtotal, Discount and Total.
