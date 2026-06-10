# Lab Index Page Generator

A premium, highly-customizable HTML, CSS, and vanilla JS tool designed to generate clean, professional index pages for lab notebooks, reports, or dossiers. Fits onto standard paper sizes (A4, US Letter, A3, A5) for instant print or save to PDF.

## 📋 Features

- **Standard Dimensions**: Choose from A4, US Letter, A3, and A5 size presets with smart automatic padding adjustments.
- **Custom typography**: Instantly switch between modern sans-serif, standard serif, and tech monospace fonts.
- **Real-Time Layout adjustments**: Adjust margins (top/bottom, left/right) and row heights with dynamic preview and live calculations.
- **Customizable Borders**: Add single thin solid, double, dashed, or elegant decorative certificate-style vector borders.
- **Page Watermark**: Add custom translucent watermark text, configure its opacity, size, and rotation angle.
- **Smart Recurrence Dates Tool**: Automatically generate regular dates (daily, weekly, fortnightly) across all table rows starting from a chosen base date.
- **Dynamic Content & Editing**: Inline WYSIWYG editing directly in the printable canvas sections.
- **Export options**: Integrated print interceptor style layer configured to print directly to PDF.
- **Page Overflow Safeguard**: Live notification warning when configured row dimensions/margins exceed sheet height.

## 🚀 Getting Started

Simply open `index.html` in any web browser to run the generator. 

### Local Development / Preview
For local live-reload changes, we recommend serving the folder using Visual Studio Code's **Live Server** extension or running a basic HTTP server:
```bash
# Python 3
python -m http.server 8000
```

## 🛠️ Usage Guide
1. **Configure Document Layout**: Set size presets, typography fonts, margins, border designs, and design palette colors.
2. **Input Student Metadata**: Type student name, roll number, department, and subject in the Content sidebar panel or click directly on the preview sheet.
3. **Manage Table Grid Rows**: Adjust row count and spacing, or use "Prefill Data" to load a demonstration set of CS Digital Logic experiments.
4. **Auto-Populate Dates**: Provide a start date and click "Apply Auto-Dates" to generate dates automatically down the rows.
5. **Print or Save**: Click the "Save as PDF / Print" button to open the browser print dialog. Set "Margins" to "None" and enable "Background Graphics" in browser print settings for the best visual output.

## 📄 License
This project is open-source and licensed under the MIT License.
