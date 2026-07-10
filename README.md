# ai-invoice-processing-n8n
Built an AI-powered invoice processing workflow using n8n, Groq Llama 3.3, Gmail, and Google Sheets. The system automatically retrieves invoice PDFs from email, extracts text, uses AI to capture structured invoice details, converts the output to JSON, and stores the processed data in Google Sheets.
Features
Monitors Gmail for new invoice emails
Automatically downloads PDF invoice attachments
Extracts text from PDF invoices
Uses Groq Llama 3.3 to identify invoice details
Converts AI output into structured JSON
Stores invoice data in Google Sheets
Eliminates manual invoice data entry
End-to-end no-code automation with n8n
Workflow
Gmail Trigger
      │
      ▼
Get Message
      │
      ▼
Extract PDF Attachment
      │
      ▼
Extract Text From PDF
      │
      ▼
Groq Llama 3.3 AI
      │
      ▼
JavaScript (Parse JSON) |
Technologies Used
n8n
Groq API
Llama 3.3 70B Versatile
Gmail
Google Sheets
JavaScript
PDF Text Extraction
JSON
AI Extracted Fields

The AI extracts:

Vendor Name
Invoice Number
Invoice Date
Due Date
Bill To
Subtotal
Tax
Total Amount
Currency
Payment Status
Example AI Output
{
  "vendor": "ABC Office Supplies Pvt. Ltd.",
  "invoice_number": "INV-2026-1001",
  "invoice_date": "09-Jul-2026",
  "due_date": "19-Jul-2026",
  "bill_to": "XYZ Technologies",
  "subtotal": "3500",
  "tax": "630",
  "total": "4130",
  "currency": "INR",
  "payment_status": "Pending"
}
| Vendor                        | Invoice Number | Invoice Date | Due Date    | Bill To          | Total | Status  |
| ----------------------------- | -------------- | ------------ | ----------- | ---------------- | ----- | ------- |
| ABC Office Supplies Pvt. Ltd. | INV-2026-1001  | 09-Jul-2026  | 19-Jul-2026 | XYZ Technologies | 4130  | Pending |
Skills Demonstrated
AI Workflow Automation
Document AI
Prompt Engineering
n8n Automation
Gmail Integration
Google Sheets Automation
PDF Data Extraction
JSON Processing
JavaScript
Business Process Automation
Project Structure
AI-Invoice-Processing-System/
│
├── README.md
├── workflow.json
├── screenshots/
│   ├── workflow.png
│   ├── gmail-trigger.png
│   ├── pdf-extraction.png
│   ├── ai-agent.png
│   ├── google-sheet.png
│   └── final-workflow.png
Future Improvements
Multi-page invoice support
Automatic duplicate invoice detection
Vendor database integration
Approval workflow
Slack or Microsoft Teams notifications
Export to accounting software
OCR support for scanned invoices
Dashboard for invoice analytics
Author

Aditya Bagwe
      
      ▼
Google Sheets D
