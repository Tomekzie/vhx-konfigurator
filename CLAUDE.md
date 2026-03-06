# VHX Configurator — coding guide (short)

## Goal

Build a **step‑by‑step web configurator for VHX microscopes**. The UI should resemble **Power BI dashboards** and allow the user to select components sequentially until a full system is configured.

At the end the system must generate a **PDF in two modes**:

* **Commercial PDF** – includes prices
* **Technical PDF** – no prices, only technical description

The project should be easy to extend with new products and components.

---

# Tech Stack

Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS

Backend / Cloud Code

* Node.js
* Next.js API routes

PDF generation

* react-pdf OR Puppeteer (HTML → PDF)

Data

* JSON initially
* optional future DB (Postgres / Supabase)

---

# Core UX Layout

Layout similar to Power BI:

Left sidebar

* configuration steps

Main area

* selectable product cards

Right panel

* configuration summary
* running total price

Top bar

* project name
* progress

Buttons

* Back
* Next
* Generate PDF

---

# Configuration Steps

1 Base microscope model
2 Optical head
3 Lenses
4 Stage
5 Lighting
6 Software features
7 Accessories
8 Summary

Each step filters compatible components.

---

# Data Model

Each product:

```json
{
 "id": "lens_20",
 "category": "lens",
 "name": "Lens 20x",
 "sku": "VHX-L20",
 "price": 4500,
 "description": "Medium magnification lens",
 "rules": {
  "requires": ["head_x1"],
  "excludes": []
 }
}
```

User configuration:

```json
{
 "baseModel": "vhx_x1",
 "selected": ["head_x1","lens_20","stage_1"],
 "priceTotal": 78500
}
```

---

# Core Logic

Configurator behaves like a wizard.

Rules:

* base model must be selected first
* incompatible options are hidden
* changing base model resets incompatible parts
* price updates dynamically

Technical description is assembled from selected components.

---

# Required API

GET `/api/config`

Returns

* product list
* categories
* compatibility rules

POST `/api/validate`

Input: configuration

Returns

* valid options
* warnings

POST `/api/pricing`

Returns

* total price

POST `/api/pdf`

Input:

```
{
 config,
 mode: "commercial" | "technical"
}
```

Returns generated PDF.

---

# Suggested Project Structure

```
vhx-configurator

app/
 configurator/
 api/

components/
 configurator/
 layout/
 summary/

lib/
 rules.ts
 pricing.ts
 pdf.ts
 description.ts

data/
 products.json

```

---

# Technical Description Generator

The technical description should be automatically composed.

Example:

"The VHX system is based on the VHX‑X1 platform equipped with a high resolution optical head and interchangeable lenses enabling advanced 2D/3D observation and measurement."

Generated using selected components.

---

# Design Rules

Inspired by Power BI:

* clean UI
* card‑based selection
* subtle shadows
* rounded corners
* large spacing
* sticky summary panel

---

# Success Criteria

The configurator is complete when:

* users can configure a full microscope
* incompatible options are blocked
* pricing updates automatically
* technical description is generated
* both PDF modes work
* architecture is modular and extensible
