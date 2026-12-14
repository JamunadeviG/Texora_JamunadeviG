# Texora — Textile ERP Implementation (Phase 1)

Texora is a textile and garment business management solution built on **Frappe Framework and ERPNext**. Phase 1 combines standard ERP functionality with business-specific custom DocTypes, inventory automation, RFID workflow simulation and a custom item label to streamline textile operations, from raw material procurement and garment production to inventory, sales and dispatch.

## About Texora

Texora represents a textile manufacturing and garment business that deals with fabrics, embellished materials, and ready-made garments. Its operations span material procurement, processing, production, warehousing, sales and distribution.

### Product categories

| Category | Examples |
| --- | --- |
| Raw Materials | Greige fabric, lining fabric, embroidery materials, laces and borders |
| Semi-Finished Goods | Dyed fabric, cut panels, embroidered panels |
| Finished Fabric | Cotton, polyester and blended fabrics |
| Garments | Kurti sets, bottoms, dupattas and uniforms |
| Trims & Accessories | Zips, hooks, elastic, labels, tags and packaging |
| Services | Stitching, dyeing, embroidery and printing |

### Business workflow

```mermaid
flowchart LR
    A[Material Procurement] --> B[Raw Material Inventory]
    B --> C[Textile Processing]
    C --> D[Garment Manufacturing]
    D --> E[Quality Inspection]
    E --> F[Finished Goods Warehouse]
    F --> G[Sales and Dispatch]
    G --> H[Invoicing and Customer Service]
```

## Standard ERPNext functionality

Texora uses ERPNext's existing modules as its foundation, rather than rebuilding standard business processes.

| Module | Business functionality |
| --- | --- |
| Master Data | Company, item groups, items, item attributes and variants, UOMs, warehouses, customers and suppliers |
| Buying | Material requests, supplier quotations, purchase orders, purchase receipts and purchase invoices |
| Stock | Stock entries, material receipts, issues and transfers, stock balances, valuation and automatic reorder settings |
| Manufacturing | Bills of Materials (BOMs), operations, workstations, routings, production plans and work orders |
| Quality Management | Quality inspection templates and material or product inspections |
| Selling | Quotations, sales orders, delivery notes, product bundles and sales invoices |
| Accounts | Customer and supplier transactions, receivables, payables, payments and financial reporting |
| India Compliance | GST-related transaction fields and compliance functionality |

The modules above describe the standard business capabilities used or available in the configured ERP environment; not every listed end-to-end workflow has been independently validated in this repository.

## Custom DocTypes created

| DocType | Type | Purpose |
| --- | --- | --- |
| Design Catalog | Parent | Stores garment designs, parent item template and component templates |
| Design Order | Parent | Captures customer design orders with colour, size and quantity; links generated product bundles |
| Gate Pass | Parent | Records inward, outward and transfer movements with transaction and verification details |
| Gate Pass Item | Child | Records item, UOM, scanned quantity, verified quantity and verification status |

The Design Catalog also contains a **components** child table for component templates and quantities per set. The Design Order contains a **design_order_items** child table for colour, size, quantity and generated product bundle.

## Unique customizations

### 1. Design Catalog & Design Order

A garment design management and product bundle automation workflow.

- Custom DocTypes for reusable design definitions and garment orders.
- Define a parent garment template and associated component item templates.
- Select colour, size and quantity for each design order line.
- Automatically retrieve existing Item Variants or create new variants.
- Automatically create or reuse Product Bundles for multi-piece garment sets.
- Link the generated bundle back to the design order row.

**Business value:** Reduces repetitive item and bundle creation while maintaining consistent garment configurations.

### 2. RFID-Based Material Tracking — QR Simulation & Gate Pass

A custom material movement workflow designed to simulate RFID-enabled tracking at warehouse entry and exit points. In Phase 1, a QR image provides the transaction payload instead of a physical RFID reader.

**RFID simulation workflow**

```mermaid
flowchart LR
    A[Encoded movement data] --> B[QR image upload]
    B --> C[Decode and validate payload]
    C --> D[Populate Gate Pass and items]
    D --> E[Physical quantity verification]
    E --> F{All quantities matched?}
    F -->|Yes| G[Submit Gate Pass]
    F -->|No| H[Correct mismatch]
    H --> E
```

- Upload and decode QR images using jsQR.
- Extract transaction details, movement type, warehouse and item quantities from the encoded JSON payload.
- Support inward, outward and inter-warehouse movements.
- Capture transaction ID, scan date, vehicle number, driver name and warehouse details.
- Compare scanned quantities against physically verified quantities.
- Display item-level verification status and prevent submission when quantities do not match.

**Business value:** Improves material traceability, reduces manual entry and quantity discrepancies, and demonstrates how an RFID-based gate tracking workflow can be integrated with ERPNext. Physical RFID hardware integration is not claimed in Phase 1.

### 3. Smart Reorder Customization

An extension of ERPNext's standard **Itemwise Recommended Reorder Level** report.

- Add a warehouse selector and row-selection checkboxes.
- Add a Confirm Selected action for bulk updates.
- Send selected reorder recommendations to a whitelisted Python API.
- Create or update warehouse-specific rows in the Item Auto Reorder child table.
- Validate user permissions, warehouses and reorder values before saving.

The report is extended through JavaScript hooks and prototype method overrides without directly editing ERPNext's core source files. The warehouse selector identifies where to save the configuration; the existing report calculation is not independently made warehouse-specific.

**Business value:** Reduces manual replenishment configuration and simplifies inventory planning.

### 4. Texora Item Label

A custom item-label print format using HTML, CSS and Jinja.

- Displays company branding, item code, item name and item group.
- Retrieves the selling price dynamically from the Item Price master.
- Supports compact product labelling for warehouse and retail use.

## Technology Stack

| Layer | Technology |
| --- | --- |
| ERP Platform | Frappe Framework v16, ERPNext v16 |
| Business Apps | India Compliance |
| Backend | Python, Frappe ORM, whitelisted RPC APIs |
| Frontend | JavaScript, HTML, CSS, Frappe UI APIs |
| Item Label Print Format | Jinja templating |
| Database | MariaDB |
| Caching & Background Jobs | Redis |
| Build & Development | Frappe Bench, Node.js, Yarn, WSL2 / Ubuntu |
| RFID Workflow Simulation | QR-encoded JSON payloads, jsQR |

## Implementation approach

- Reuse standard ERPNext DocTypes, reports and business workflows wherever possible.
- Introduce custom DocTypes, client scripts, server-side controllers and RPC APIs for Texora-specific requirements.
- Extend existing reports using hooks rather than editing framework source files directly.
- Apply validation and permission checks before persisting custom business data.

---

*Texora — Technology woven into textile business operations.*
