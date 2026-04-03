# Purchase Order JSON Schema

This document defines the strict structure required for purchase order (PO) extraction. Every extracted PO must conform to this schema perfectly.

## Required Keys

* **`buyer`** (string): The name of the company or entity placing the order. Extracted verbatim. If absent, use `null`.
* **`supplier`** (string): The name of the vendor or supplier receiving the order. Extracted verbatim. If absent, use `null`.
* **`po_number`** (string): The unique purchase order identifier assigned by the buyer. Kept as a string to preserve alphanumeric characters. If absent, use `null`.
* **`date`** (string): The date the purchase order was issued. Must be strictly formatted as `YYYY-MM-DD`. If absent, use `null`.
* **`delivery_date`** (string | null): The requested or scheduled date for delivery of goods/services. Must be strictly formatted as `YYYY-MM-DD`. If absent, explicitly use `null`.
* **`currency`** (string): The 3-letter ISO 4217 standard currency code (e.g., `USD`, `INR`, `JPY`). If absent, use `null`.
* **`total`** (float): The final total amount approved on the purchase order. Formatted as a numeric float. If absent, use `null`.
* **`items`** (array of objects): A list of the individual goods or services ordered. If no items are listed, use an empty array `[]`. Each object within the array must strictly contain:
    * **`item_name`** (string): The name, description, or part number of the product or service ordered. If absent, use `null`.
    * **`quantity`** (int): The amount or number of units requested. Formatted as an integer. If absent, use `null`.
    * **`unit_price`** (float): The agreed-upon price per unit. Formatted as a numeric float. If absent, use `null`.
