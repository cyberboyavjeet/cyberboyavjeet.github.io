# Certificates Folder

Place your certificate PDF files here. They will be viewable on the portfolio website via the "View Certificate" buttons.

## Expected File Names

The website currently looks for these filenames (rename your PDFs to match):

| Certificate | Expected Filename |
|---|---|
| NPTEL - Advanced Computer Networks | `nptel_advanced_computer_networks.pdf` |
| IBM - Artificial Intelligence | `ibm_artificial_intelligence.pdf` |
| Google GDG Hackathon | `gdg_hackathon.pdf` |

## Adding New Certificates

To add more certificates to the website:

1. Place the PDF file in this `certificates/` folder
2. Add a new `<div class="cert-card">` block in `index.html` inside the `.cert-grid`
3. Use the `openPDF('certificates/YOUR_FILE.pdf', 'Certificate Title')` function in the button's onclick

## Naming Convention

Use lowercase with underscores: `issuer_certificate_name.pdf`

Examples:
- `nptel_advanced_computer_networks.pdf`
- `ibm_artificial_intelligence.pdf`
- `coursera_machine_learning.pdf`
