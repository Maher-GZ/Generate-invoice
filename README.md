# Generate-invoice
Generate custom PDF invoices in Bubble (low code) with support for logos, buyer &amp; seller details, line items, totals, and automatic file generation.

Follow these steps after installing the plugin in your Bubble application.

## Step 1 — Add the Generate Invoice Action



![Add the Generate Invoice action](docs/images/01-add-generate-invoice-action.png)

## Step 2 — Choose Static and Dynamic Data

Use static values for information that stays the same on every invoice. Use dynamic Bubble expressions for information that changes with each order.

| Data | Recommended source |
| --- | --- |
| Company logo | Static image |
| Company name | Static text |
| Website | Static text |
| Support email | Static text |
| Invoice colors | Static hexadecimal colors |
| Currency | Static text |
| Seller details | Static text |
| Invoice number | Current order or invoice |
| Invoice date | Current date/time or invoice date |
| Payment status | Current order or payment |
| Buyer details | Current customer or order |
| Products | Current order's list of items |
| Shipping | Current order or delivery method |

## Step 3 — Complete the Branding Fields

| Input | What to enter | Example |
| --- | --- | --- |
| `company_logo` | Upload or select the company logo image. | Static logo image |
| `company_name` | The company name displayed in the invoice header. | `YAD` |
| `website` | The company website. | `yadmade.co` |
| `support_mail` | The company support email. | `info@yadmade.co` |
| `primary_color` | Main header color in hexadecimal format. | `#F5F0EA` |
| `secondary_color` | Secondary and border color. | `#9A8175` |
| `accent_color` | Table and highlight color. | `#6D2E46` |
| `currency` | Currency symbol or code. | `$`, `EGP`, `USD` |

Use the complete hexadecimal format, including `#`.

![Branding fields](docs/images/02-branding-fields.png)

## Step 4 — Complete the Invoice Fields

| Input | What to enter | Example |
| --- | --- | --- |
| `invoice_number` | A unique invoice number from the current order or invoice. | `INV-1001` |
| `invoice_date` | The invoice date. | `Current date/time` |
| `payment_status` | The current payment status. | `Paid`, `Pending`, `Unpaid` |
| `notes` | Optional message displayed below the totals. | `Thank you for your order.` |
| `payment_terms` | Optional payment instructions if notes are empty. | `Payment due within 7 days.` |

Use text for long invoice numbers. Do not convert them to numbers because Bubble may round them.

![Invoice fields](docs/images/03-invoice-fields.png)

## Step 5 — Complete the Seller Fields

Seller information is normally static because it belongs to your company.

| Input | What to enter | Example |
| --- | --- | --- |
| `seller_name` | Seller or business name. | `YAD` |
| `business_address` | Full business address. | `Cairo, Egypt` |
| `seller_phone_number` | Business phone number as text. | `+20 100 000 0000` |

## Step 6 — Complete the Buyer Fields

Use information from the current customer, order, or invoice.

| Input | What to enter | Example Bubble source |
| --- | --- | --- |
| `buyer_name` | Customer's full name. | `Current Order's Customer's Name` |
| `buyer_email` | Customer's email address. | `Current Order's Customer's Email` |
| `buyer_address` | Customer's billing or delivery address. | `Current Order's Address` |
| `buyer_phone_number` | Customer's phone number as text. | `Current Order's Phone Number` |

![Seller and buyer fields](docs/images/04-seller-buyer-fields.png)

## Step 7 — Connect the Product Lists

All product inputs are lists. They must come from the same list of order items and use the same sorting order.

Example source list:

```text
Current Order's Order Items
```

| Input | Example Bubble expression |
| --- | --- |
| `product_names` | `Current Order's Order Items:each item's Product's Name` |
| `product_images` | `Current Order's Order Items:each item's Product's Image` |
| `product_unit_price` | `Current Order's Order Items:each item's Unit Price` |
| `product_quantity_for_each_product` | `Current Order's Order Items:each item's Quantity` |

The values at the same position must describe the same product:

| List position | Name | Image | Unit price | Quantity |
| --- | --- | --- | --- | --- |
| 1 | Product 1 | Product 1 image | Product 1 price | Product 1 quantity |
| 2 | Product 2 | Product 2 image | Product 2 price | Product 2 quantity |
| 3 | Product 3 | Product 3 image | Product 3 price | Product 3 quantity |

Do not use separate searches with different sorting. If a product has no image, use a placeholder image when possible so list positions remain aligned.

An empty, corrupted, unsupported, oversized, or slow image is skipped without stopping the invoice.

![Product list fields](docs/images/05-product-list-fields.png)

## Step 8 — Connect the Shipping Lists

Shipping names and fees must use the same order.

| Input | What to enter | Example |
| --- | --- | --- |
| `shipping_costs_names` | A list of shipping charge names. | `Delivery`, `Express Shipping` |
| `shipping_costs_fees` | A list of matching shipping fees. | `50`, `100` |

Example:

| List position | Shipping name | Shipping fee |
| --- | --- | --- |
| 1 | Delivery | 50 |
| 2 | Express service | 100 |

If the invoice has no shipping charges, leave both lists empty.

![Shipping fields](docs/images/06-shipping-fields.png)

## Step 9 — Generate the Invoice

1. Confirm that all required values are connected.
2. Confirm that all product lists use the same source and sorting.
3. Run the workflow.
4. The action returns:

```text
Result of step X's base64
```

This result contains the generated PDF as Base64 text.

## Step 10 — Upload the Invoice

The Base64 result is not a public file URL.

1. Add the plugin's **Upload Invoice** action immediately after **Generate Invoice**.
2. Set the Upload Invoice Base64 input to:

   ```text
   Result of step X's base64
   ```

3. Run the Upload Invoice action.
4. Use the URL returned by the Upload Invoice action.

![Upload Invoice workflow](docs/images/07-upload-invoice-action.png)

## Step 11 — Use the Invoice URL

Use the returned URL to:

- save the invoice URL in the database;
- open the invoice in a new browser tab;
- add it to a download button;
- send it by email;
- show it on an order-confirmation page.

![Complete invoice workflow](docs/images/08-complete-workflow.png)

## Quick Check

Before testing, confirm:

- the company logo is an image;
- colors include `#`;
- invoice and phone numbers are treated as text;
- all product lists use the same order;
- product prices and quantities are numbers;
- shipping names and fees use the same order;
- the Upload Invoice action receives the Base64 result from Generate Invoice.


