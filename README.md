Product Catalog & Quotations

A single-page application for tile and sanitary ware stores: manage product samples and pricing, maintain an image library, calculate required quantities (boxes of tiles and other materials), generate quotations, create sales and purchase invoices, track customer balances, and handle data backups/trash.

Important Note

Data storage, image handling, and file export functionality rely on the Claude "Artifacts" environment (via `window.claude`: `db`, `assets`, `downloads`). If you open this page on GitHub Pages or directly from a local file:

The user interface will remain visible, and calculation tools will still function.
Data and images cannot be saved, and backup files cannot be downloaded (the page will display as a "Preview").

To use the application with persistent data, please run it within the Claude environment. To run it independently outside of Claude, you would need to replace the current storage mechanism with an alternative service (such as Firebase or Supabase).

Structure
`index.html`: The entire application is contained within a single file; no installation is required.
Invoice-to-image generation: Powered by `html2canvas 1.4.1` (loaded via CDNJS).
The file contains no product data, customer information, or secret keys.
