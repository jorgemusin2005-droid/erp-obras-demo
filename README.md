# Construction ERP Portfolio Demo

A visual case study of a web app for electrical installation businesses. It brings budgets, costs, collections and supplier invoices into the same workflow so a team can review job margins and flag invoice discrepancies.

This public repository contains the walkthrough and four screenshots. All businesses, documents, figures and people shown in the demo data are fictional.

## Application and workflow

**Stack of the application shown** · PHP 8.3, Laravel 13, Blade, SQLite, Vite, Tailwind CSS and PHPUnit.

```mermaid
flowchart LR
    Estimate["Itemised estimate"] --> Job["Job tracking"]
    Costs["Materials, labour and allocated overheads"] --> Job
    Collections["Customer collections"] --> Job
    Job --> Margin["Net margin review"]
    Delivery["Supplier delivery note"] --> Compare["Reconciliation"]
    Invoice["Supplier invoice"] --> Compare
    Compare --> Review["Discrepancy review"]
```

## Explore the demo

Open this README in GitHub to follow the walkthrough in your browser.

1. Open the dashboard to see liquidity, outstanding payments and six months of activity.
2. Follow job `DEMO-104` from its itemised estimate to recorded costs, collections and net margin.
3. Find invoice `FAC-DEMO-221` and review the example mismatch against its delivery note.

### Operations dashboard

![Operations dashboard showing liquidity and income and expenditure trends](docs/capturas/01-panel.jpg)

### Itemised estimate

![Itemised estimate for the fictional Centro Cultural Horizonte job](docs/capturas/02-presupuesto.jpg)

### Job performance

![Job view with costs, net margin and collections](docs/capturas/03-obra.jpg)

### Supplier invoices

![Supplier invoice view with a flagged discrepancy](docs/capturas/04-facturas.jpg)
