# 💻 Deluge Code Examples

## Smart Supply Chain Management System

This document presents selected Deluge implementations extracted from the Zoho Creator application export.

## 1. Automatic Stock Status Update

**Workflow:** Auto_Update_Stock_Status

**Form:** Warehouse Stock

**Trigger:** On successful form submission – Created or Edited.

```java
if(input.Available_Quantity <= 0)
{
    input.Stock_Status = "Out of Stock";
}
else if(input.Available_Quantity <= input.Reorder_Level)
{
    input.Stock_Status = "Low Stock";
}
else
{
    input.Stock_Status = "In Stock";
}
```

**Purpose:** Automatically updates stock availability status based on available quantity and reorder level.

## 2. Warehouse Stock Transfer

**Workflow:** Process_Stock_Transfer

**Form:** Stock Transfers

**Trigger:** On successful form submission – Created or Edited.

**Implementation highlights:**
- Checks whether transfer status is Transferred.
- Prevents duplicate stock updates using Stock_Updated.
- Validates transfer quantity and warehouse selection.
- Deducts stock from the source warehouse.
- Adds stock to the destination warehouse.
- Creates Stock In and Stock Out movement records.

## 3. Stock Adjustment

**Workflow:** Process_Stock_Adjustment

**Form:** Stock Adjustment Requests

**Trigger:** On successful form submission – Created or Edited.

**Implementation highlights:**
- Processes approved adjustment requests.
- Finds the matching product and warehouse stock record.
- Updates Available_Quantity using Counted_Quantity.
- Recalculates Stock_Status.
- Changes request status to Applied.

## 4. Invoice Payment Status Automation

**Workflow:** Update_Invoice_Payment_Status

**Form:** Payment Notes

**Trigger:** On successful form submission – Created or Edited.

```java
invoiceRecord = Invoices[ID == input.Invoice];

if(invoiceRecord.count() > 0)
{
    totalPaid = 0.0;

    for each paymentRecord in Payment_Notes[Invoice == input.Invoice]
    {
        totalPaid = totalPaid + ifnull(paymentRecord.Payment_Amount,0.0);
    }

    invoiceRecord.Amount_Paid = totalPaid;

    if(totalPaid <= 0)
    {
        invoiceRecord.Payment_Status = "Unpaid";
    }
    else if(totalPaid < invoiceRecord.Invoice_Amount)
    {
        invoiceRecord.Payment_Status = "Partially Paid";
    }
    else
    {
        invoiceRecord.Payment_Status = "Paid";
    }
}
```

**Purpose:** Calculates total payments associated with an invoice and automatically updates its payment status.

## 5. Product Return Processing

**Workflow:** Process_Return_Product

**Form:** Return Product

**Trigger:** On successful form submission – Created or Edited.

**Implementation highlights:**
- Processes returns only when status is Completed.
- Prevents duplicate stock updates using Stock_Updated.
- Validates return quantity, product and warehouse.
- Adds returned quantity to warehouse stock.
- Updates stock availability status.

## 6. Stock Movement Tracking

**Workflow:** Track_Stock_Quantity_Changes

**Form:** Warehouse Stock

**Implementation highlights:**
- Compares current and previously recorded quantities.
- Calculates stock quantity differences.
- Records Stock In movements for increases.
- Records Stock Out movements for decreases.
- Updates the last recorded quantity.

## 7. Return Stock Movement History

**Workflow:** Record_Return_In_Stock_movements

**Form:** Return Product

**Implementation highlights:**
- Records completed product returns.
- Checks existing movement records using the return reference.
- Prevents duplicate movement history entries.
- Creates a Stock In movement record.
- Does not update warehouse quantity again.

## Development Concepts Demonstrated

- Deluge scripting
- Conditional logic
- For-each loops
- Zoho Creator form operations
- Record retrieval and updates
- Workflow automation
- Inventory validation
- Duplicate prevention
- Business process automation

---

**Platform:** Zoho Creator  
**Language:** Deluge  
**Project:** Smart Supply Chain Management System  
**Developer:** M Akash
