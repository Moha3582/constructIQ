# constructIQ

ConstructIQ Saudi | نظام المعلومات الإنشائية

An enterprise-grade intelligence dashboard and document-management platform tailored to Saudi Arabia’s Vision 2030 Giga Projects (such as NEOM, Red Sea, Qiddiya, and Diriyah Gate). The application consolidates interactive spatial analytics, 3D building information modeling (BIM), multi-format document indexing, and a conversational AI assistant using Gemini 2.5 Flash into a single, cohesive, client-side viewport.

🇸🇦 Aesthetic & Saudi Enterprise Standards

Dual-Language Interface: Seamless support for English (Inter font, Left-to-Right) and Arabic (Tajawal font, Right-to-Left alignment).

Brand Colors: Standardized on "Vision Green" (#006C35) as the primary brand tone to align with high-end KSA government and corporate portals.

Premium Theme Control: Smooth transition between custom dark-mode and light-mode system themes.

Responsive Layout: A modular interface with a resizable sidebar, fluid viewports, and clean spacing metrics designed for desktops, tablets, and field devices.

🚀 Key Features

1. Vision 2030 Portfolio Dashboard

Provides key metrics including overall portfolio completion rate ($82\%$), environmental and safety compliance rating ($94\%$), and safety index metrics (0.02 LTI).

Visualizes real-time progression milestones for active Giga Projects via responsive status indicators.

2. Interactive 3D BIM Viewer

Leverages Three.js to render high-fidelity client-side structural mockups of building elements, floor slabs, and columns.

Features drag-to-orbit and manual orientation controls to allow engineers to inspect layouts directly in the browser viewport.

3. Geospatial GIS Heatmap

Displays heat maps overlaying Saudi Giga Projects (e.g., NEOM grid, Southern transit hub) on a simulated canvas.

Distinguishes between active zones of Low, Medium, and High activity using intuitive opacity-based visual states.

4. Advanced Multi-Format Document Processor

Supports uploading and parsing multiple files simultaneously.

Extractable formats include:

PDF: Loops through all pages and renders each onto a high-fidelity canvas stream using pdf.js.

DOCX: Parses headings, paragraphs, and raw text structures dynamically via mammoth.js.

XLSX: Generates organized HTML data tables using xlsx.js (SheetJS) with dedicated sheet selection.

TXT / CSV: Reads plaintext content instantly inside clean code wrappers.

Images (PNG, JPG, GIF): Generates active object URLs for inline previewing.

5. Context-Aware AI Assistant (Gemini 2.5 Flash)

Queries the Gemini 2.5 Flash API (gemini-2.5-flash) dynamically.

Automatically captures all uploaded, indexed document contexts and passes them to the model's system prompt.

Maintains real-time messaging histories with animated thinking status transitions.

🛠️ Architecture & Core Dependencies

The application is built completely as a self-contained single-file HTML file to guarantee instantaneous delivery, offline sandbox capabilities, and simple deployments.

UI Styles: Tailwind CSS v3

Icons: Lucide Icons Library

3D Graphics: Three.js (r128)

PDF Engine: PDF.js v3

DOCX Engine: Mammoth.js v1.6.0

Spreadsheet Engine: SheetJS / XLSX v0.18.5

📖 How to Get Started

1. Installation

Because ConstructIQ Saudi is built within a single, static HTML document, no compilation or local package setup is necessary:

Save the constructiq_saudi.html file to your local directory.

Double-click the file to open it in any modern web browser (Chrome, Edge, Safari, Firefox).

2. Setting Up the AI Assistant

Locate the API Key field in the upper right header.

Enter your Gemini API Key.

Note: The application falls back gracefully to standard proxy environment parameters if left empty.

Verify that the key status indicator switches to an active green checkmark.

3. Analyzing Documents

Drag or click the Upload Files section on the left sidebar.

Select your construction contracts, spreadsheets, or layout PDFs.

Once processed, click on any document item listed under DOCUMENTS / المستندات to view its full rendering.

Open the ASSISTANT panel on the right sidebar, enter your query (e.g., "What is the completion timeline mentioned in Section 4?"), and hit QUERY. The assistant will analyze your active documents and return specific, localized citations.
