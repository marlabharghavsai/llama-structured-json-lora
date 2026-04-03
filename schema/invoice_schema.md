# Invoice JSON Schema

This document defines the strict structure required for invoice extraction. Every extracted invoice must conform to this schema perfectly.

## Required Keys

* **`vendor`** (string): The registered name of the business or entity issuing the invoice. Extracted verbatim. If absent, use `null`.
* **`invoice_number`** (string): The unique identifier assigned by the vendor for this transaction. Kept as a string to preserve alphanumeric characters. If absent, use `null`.
* **`date`** (string): The date the invoice was issued. Must be strictly formatted as `YYYY-MM-DD`. If absent or illegible, use `null`.
* **`due_date`** (string | null): The date by which payment is expected. Must be formatted as `YYYY-MM-DD`. If the field does not exist on the invoice, explicitly use `null`.
* **`currency`** (string): The 3-letter ISO 4217 standard currency code (e.g., `USD`, `EUR`, `GBP`). If the symbol instead of the code is present, convert it to the ISO code. If absent, use `null`.
* **`subtotal`** (float): The total invoice amount before any taxes, discounts, or shipping are applied. Formatted as a numeric float. If absent, explicitly use `null`.
* **`tax`** (float | null): The total tax amount applied to the invoice. Formatted as a numeric float. If the invoice does not mention tax or is tax-exempt, use `null`.
* **`total`** (float): The final total amount to be paid by the buyer. Formatted as a numeric float. If absent, use `null`.
* **`line_items`** (array of objects): A list of the individual items or services billed. If no line items are listed, use an empty array `[]`. Each object within the array must strictly contain:
    * **`description`** (string): The name or description of the product or service. If absent, use `null`.
    * **`quantity`** (int): The number of units billed for this item. Formatted as an integer. If absent, use `null`.
    * **`unit_price`** (float): The price per single unit of the item before tax. Formatted as a numeric float. If absent, use `null`.
