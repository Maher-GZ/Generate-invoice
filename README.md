# Generate-invoice
Generate custom PDF invoices in Bubble (low code) with support for logos, buyer &amp; seller details, line items, totals, and automatic file generation.

Follow these steps after installing the plugin in your Bubble application.

## Step 1 — Add the Generate Invoice Action



![Add the Generate Invoice action](https://raw.githubusercontent.com/Maher-GZ/Generate-invoice/refs/heads/master/Screenshot%202026-07-25%20030633.png)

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

![Branding fields](https://raw.githubusercontent.com/Maher-GZ/Generate-invoice/refs/heads/master/Screenshot%202026-07-25%20030653.png)

## Step 4 — Complete the Invoice Fields

| Input | What to enter | Example |
| --- | --- | --- |
| `invoice_number` | A unique invoice number from the current order or invoice. | `INV-1001` |
| `invoice_date` | The invoice date. | `Current date/time` |
| `payment_status` | The current payment status. | `Paid`, `Pending`, `Unpaid` |
| `notes` | Optional message displayed below the totals. | `Thank you for your order.` |
| `payment_terms` | Optional payment instructions if notes are empty. | `Payment due within 7 days.` |

Use text for long invoice numbers. Do not convert them to numbers because Bubble may round them.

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

![Product list fields](https://raw.githubusercontent.com/Maher-GZ/Generate-invoice/refs/heads/master/Screenshot%202026-07-25%20030709.png)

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


## Step 9 — Generate the Invoice

1. Confirm that all required values are connected.
2. Confirm that all product lists use the same source and sorting.
3. Run the workflow.
4. The action returns:

```text
Result of step X's base64
```

This result contains the generated PDF as Base64 text.

## Upload the Generated PDF

The **Generate Invoice** action returns the PDF as Base64 content. Use **Upload PDF** action to upload it to Bubble and receive a downloadable file URL.

### 1. Create the Upload API Workflow

1. Open **Backend Workflows** in Bubble.
2. Create a new API workflow.
3. Name it:

```text
upload_invoice
```

4. Add a workflow parameter with these settings:

| Setting | Value |
|---|---|
| Parameter name | `file` |
| Parameter type | `file` |

> Remember the parameter name. You must enter the same value in the **File input name** field.

![Create the upload API workflow](https://github.com/Maher-GZ/Generate-invoice/blob/master/Screenshot%202026-07-25%20030754.png?raw=true)


### 2. Return the Uploaded File URL

Inside the `upload_invoice` API workflow:

1. Add the action **Return data from API**.
2. Add a response value containing the uploaded file’s URL.
3. Optionally save the file URL in your database before returning it.

The workflow URL should look like this:

```text
https://your-app.bubbleapps.io/version-test/api/1.1/wf/upload_invoice
```
![Create the upload API workflow](https://raw.githubusercontent.com/Maher-GZ/Generate-invoice/refs/heads/master/Screenshot%202026-07-25%20030809.png)
For the live application, use:

```text
https://your-app.bubbleapps.io/api/1.1/wf/upload_invoice
```

Replace `your-app` with your Bubble application name.

### 3. Add the Upload Invoice Action

After the **Generate Invoice** action:

1. Click **Add an action**.
2. Select **Plugins**.
3. Select **Upload Invoice** from the PDF Conjurer plugin.

![Configure the Upload PDF action](https://raw.githubusercontent.com/Maher-GZ/Generate-invoice/refs/heads/master/Screenshot%202026-07-25%20030731.png)

### 4. Configure the Upload PDF Fields

| Upload Invoice field | Value |
|---|---|
| Upload file URL | The URL of the `upload_invoice` API workflow |
| File input name | `file` |
| File name | A file name ending in `.pdf` |
| Content | `Result of step 1 (Generate Invoice)'s base64` |
| Authentication | Leave empty unless the API workflow requires authentication |

Example file name:

```text
Invoice-1001.pdf
```

You can create a dynamic file name:

```text
Invoice-[Invoice Number].pdf
```

### 5. Use the Uploaded File URL

The **Upload PDF** action returns the URL of the uploaded PDF.

You can use this URL to:

- Save the invoice in the database.
- Display a download button.
- Open the invoice in a new browser tab.
- Send the invoice by email.
- Attach the invoice to an order.

Example workflow:

```text
Step 1: Generate Invoice
Step 2: Upload PDF
Step 3: Save Result of step 2's file URL
```

### Important

- The file name must end with `.pdf`.
- The **File input name** must exactly match the API workflow’s file parameter.
- Use the test workflow URL during development.
- Use the live workflow URL after deploying the application.
- The generated Base64 content must come from the completed **Generate Invoice** action.
## Step 11 — Use the Invoice URL

Use the returned URL to:

- save the invoice URL in the database;
- open the invoice in a new browser tab;
- add it to a download button;
- send it by email;
- show it on an order-confirmation page.

