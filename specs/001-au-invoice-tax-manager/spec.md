# Feature Specification: Australian Invoice Tax Management System

**Feature Branch**: `001-au-invoice-tax-manager`
**Created**: 2025-11-08
**Status**: Draft
**Input**: User description: "build a gradio app that which use a local model Qwen/Qwen2.5-VL-7B-Instruct-AWQ, use gpu, the app main purpose is for a Au small business to record all the invoice details for tax purpose. so make sure it fullfil the AU tax regulation. it should be allow user to upload a invoice pic, then it can extract all required details for tax, then the ppage should have show all major extracted details like date, amount, gst etc for validation, then it will pass to database and add it to a spreadsheet as well. so you may have to create a spreadsheet template for record as well. beside as Qwen/Qwen2.5-VL-7B-Instruct-AWQ support chatting, i also want there a chatbot which mainly focus on the invoice data in database and also AU tax regulation(we could download from AU tax government page)."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Invoice Upload and Data Extraction (Priority: P1)

As a small business owner in Australia, I need to upload invoice images and have the system automatically extract tax-relevant information so that I can quickly record business expenses without manual data entry.

**Why this priority**: This is the core value proposition - automating invoice data entry. Without this, the entire system has no purpose. This is the minimum viable product that delivers immediate time-saving value.

**Independent Test**: Upload a sample Australian invoice image (PDF or photo), verify the system extracts supplier name, ABN, date, amounts, GST, and line items correctly, and displays them for validation. Success means the extraction accuracy is sufficient for business use.

**Acceptance Scenarios**:

1. **Given** a user has a standard Australian tax invoice image, **When** they upload the image through the interface, **Then** the system extracts and displays invoice number, supplier details (name, ABN), invoice date, line items, subtotal, GST amount, and total amount within 10 seconds
2. **Given** the system has extracted invoice data, **When** the user reviews the extracted fields, **Then** all mandatory Australian tax invoice fields are clearly labeled and editable for corrections
3. **Given** extracted data contains errors, **When** the user corrects any field, **Then** the correction is immediately reflected and saved with the record
4. **Given** an invoice image is poor quality or unclear, **When** extraction confidence is low, **Then** the system highlights uncertain fields for manual review
5. **Given** an invoice is in a non-standard format, **When** extraction is attempted, **Then** the system still extracts whatever fields it can identify and flags missing required fields

---

### User Story 2 - Data Validation and Storage (Priority: P2)

As a small business owner, I need to validate extracted invoice data and save it to both a database and spreadsheet so that I have reliable records for tax purposes and can access my data in multiple formats.

**Why this priority**: Once extraction works (P1), we need reliable storage. This enables tax compliance and record-keeping, which is legally required. Without storage, the extraction is useless.

**Independent Test**: After extracting invoice data, validate the required fields are present, save to database, export to spreadsheet, and verify both contain the same accurate data with proper Australian tax invoice formatting.

**Acceptance Scenarios**:

1. **Given** invoice data has been extracted and validated, **When** the user confirms the data is correct, **Then** the system saves a complete record to the database with a unique identifier and timestamp
2. **Given** invoice data is saved to the database, **When** the save operation completes, **Then** the same data is automatically appended to a spreadsheet file with all required tax fields
3. **Given** required fields are missing or invalid, **When** the user attempts to save, **Then** the system prevents saving and highlights which fields need correction
4. **Given** a valid ABN format is required, **When** the user enters an ABN, **Then** the system validates it follows the 11-digit Australian Business Number format
5. **Given** GST calculations need verification, **When** viewing invoice data, **Then** the system calculates and displays whether GST amount matches 10% of the GST-inclusive portion

---

### User Story 3 - Tax Regulation Chatbot (Priority: P3)

As a small business owner, I need to ask questions about my invoice data and Australian tax regulations so that I can understand my tax obligations and query my records conversationally.

**Why this priority**: This adds convenience and intelligence on top of the core record-keeping (P1, P2). It helps users understand their data and compliance requirements but isn't essential for basic tax record-keeping.

**Independent Test**: Ask the chatbot questions like "What are my total expenses for Q2 2024?", "Do I need to register for GST?", "What invoices are missing ABN?", and verify it provides accurate answers based on stored data and Australian tax regulations.

**Acceptance Scenarios**:

1. **Given** invoice records exist in the database, **When** the user asks "What is my total spending this month?", **Then** the chatbot calculates and reports the sum of all invoice totals for the current month
2. **Given** the user needs tax guidance, **When** they ask "What is the GST threshold for registration?", **Then** the chatbot provides the current Australian GST registration threshold ($75,000 turnover) with reference to ATO guidelines
3. **Given** the user wants to find specific invoices, **When** they ask "Show me invoices from supplier X", **Then** the chatbot retrieves and summarizes matching invoices with key details
4. **Given** the user asks about missing information, **When** they query "Which invoices are missing ABN?", **Then** the chatbot identifies and lists all invoices without valid ABN records
5. **Given** the user needs BAS reporting help, **When** they ask about quarterly reporting requirements, **Then** the chatbot explains BAS obligations and summarizes relevant transaction totals from stored data

---

### User Story 4 - Spreadsheet Template and Export (Priority: P2)

As a small business owner, I need a pre-formatted spreadsheet template that matches Australian tax requirements so that my records are organized correctly for my accountant and ATO compliance.

**Why this priority**: This is part of the storage solution (linked to P2) but focuses on the export format. Accountants and BAS agents often work with spreadsheets, so proper formatting is crucial for usability.

**Independent Test**: Generate or download the spreadsheet template, verify it contains columns for all required Australian tax invoice fields, save multiple invoices, and confirm the spreadsheet is readable by common spreadsheet applications with proper formatting.

**Acceptance Scenarios**:

1. **Given** the system initializes for the first time, **When** the user accesses the spreadsheet feature, **Then** a template spreadsheet is created with columns for: Date, Invoice Number, Supplier Name, Supplier ABN, Description, Subtotal, GST Amount, Total Amount, Payment Status, Category
2. **Given** invoice records are being saved, **When** each invoice is confirmed, **Then** a new row is appended to the spreadsheet with all fields properly formatted (dates as DD/MM/YYYY, currency as AUD with 2 decimals)
3. **Given** the user needs to share records with their accountant, **When** they export the spreadsheet, **Then** the file is in a standard format (CSV or XLSX) compatible with Excel, Google Sheets, and accounting software
4. **Given** the spreadsheet contains multiple months of data, **When** viewing the file, **Then** records are sorted chronologically and include summary totals for GST and total expenses
5. **Given** data integrity is critical for tax purposes, **When** comparing database records to spreadsheet rows, **Then** all entries match exactly with no data loss or corruption

---

### Edge Cases

- What happens when an uploaded image contains multiple invoices on one page?
- How does the system handle invoices in languages other than English (e.g., receipts with Chinese characters but Australian ABN)?
- What happens when an invoice has $0 GST (GST-free items like basic food, medical, education)?
- How does the system handle credit notes or refund invoices (negative amounts)?
- What happens when the same invoice is uploaded twice (duplicate detection)?
- How does the system handle handwritten invoices or receipts with poor image quality?
- What happens when GST amount doesn't match the expected 10% calculation (rounding differences, mixed GST/GST-free items)?
- How does the system handle tax invoices vs. recipient-created tax invoices (RCTI)?
- What happens when ABN lookup is needed but no internet connection is available?
- How does the system handle invoices with foreign currency amounts?
- What happens when the database or spreadsheet file is corrupted or inaccessible?
- How does the system handle concurrent users uploading invoices simultaneously?

## Requirements *(mandatory)*

### Functional Requirements

#### Invoice Processing

- **FR-001**: System MUST accept invoice images in common formats (JPEG, PNG, PDF) up to 10MB file size
- **FR-002**: System MUST extract the following fields from Australian tax invoices: Invoice Number, Invoice Date, Supplier Name, Supplier ABN, Line Item Descriptions, Amounts (Subtotal, GST, Total)
- **FR-003**: System MUST display extracted data in editable fields for user validation before saving
- **FR-004**: System MUST highlight fields with low extraction confidence for user review
- **FR-005**: System MUST allow users to manually correct any extracted field
- **FR-006**: System SHOULD process each invoice upload as efficiently as possible (processing time will vary based on hardware GPU capabilities and model performance - no hard limit enforced)

#### Australian Tax Compliance

- **FR-007**: System MUST validate ABN format (11-digit Australian Business Number)
- **FR-008**: System MUST calculate and verify GST amounts at 10% of GST-exclusive amounts or 1/11 of GST-inclusive amounts
- **FR-009**: System MUST flag invoices missing required tax invoice elements as defined by Australian tax law (supplier identity, ABN if registered, date, description, amount, GST status)
- **FR-010**: System MUST support GST-free items (0% GST) and correctly categorize them
- **FR-011**: System MUST distinguish between tax invoices (≥$82.50 including GST) and regular receipts
- **FR-012**: System MUST record invoice dates in DD/MM/YYYY format (Australian standard)

#### Data Storage

- **FR-013**: System MUST save validated invoice records to a persistent database with unique identifiers
- **FR-014**: System MUST prevent duplicate invoice entries (same invoice number and supplier combination within a configurable time window - default 12 months)
- **FR-015**: System MUST export invoice data to a spreadsheet file automatically when records are saved
- **FR-016**: System MUST maintain data integrity between database and spreadsheet (both must contain identical records)
- **FR-017**: System MUST timestamp all records with creation and last modification times
- **FR-018**: System MUST retain all invoice records for a minimum of 10 years to ensure maximum legal protection and compliance with Australian tax record-keeping requirements

#### Spreadsheet Template

- **FR-019**: System MUST provide a pre-formatted spreadsheet template with columns for all required tax invoice fields
- **FR-020**: System MUST format currency values in AUD with 2 decimal places
- **FR-021**: System MUST sort spreadsheet records chronologically by invoice date
- **FR-022**: System MUST calculate summary totals (total expenses, total GST) in the spreadsheet
- **FR-023**: System MUST export spreadsheets in standard formats compatible with Excel and Google Sheets

#### Tax Regulation Chatbot

- **FR-024**: System MUST provide a conversational interface for querying invoice data
- **FR-025**: System MUST answer questions about stored invoice data (totals, summaries, specific invoices)
- **FR-026**: System MUST provide information about Australian GST regulations based on ATO guidelines
- **FR-027**: System MUST identify and report data quality issues (missing ABNs, invalid GST calculations, incomplete records)
- **FR-028**: System MUST support queries in natural language (e.g., "What did I spend last month?", "Show invoices over $1000")
- **FR-029**: System MUST cite sources when providing tax regulation information

#### User Interface

- **FR-030**: System MUST provide clear visual feedback during invoice processing (upload progress, extraction status)
- **FR-031**: System MUST clearly indicate which fields are required vs. optional
- **FR-032**: System MUST provide error messages that explain what went wrong and how to fix it
- **FR-033**: System MUST allow users to cancel uploads or data entry in progress
- **FR-034**: System MUST confirm successful saves with clear visual feedback

### Key Entities

- **Invoice Record**: Represents a single business expense invoice with fields including unique ID, invoice number, invoice date, supplier details (name, ABN), line items (description, amount, GST status), financial totals (subtotal, GST amount, total), upload timestamp, last modified timestamp, processing status, user corrections/notes, and image file reference.

- **Supplier**: Represents a business entity that issues invoices, with attributes including name, ABN (11-digit Australian Business Number), contact information (address, phone, email if available), GST registration status, and relationship to invoice records (one supplier to many invoices).

- **Line Item**: Represents individual products or services on an invoice, with attributes including description, quantity, unit price, GST status (GST-inclusive, GST-exclusive, GST-free), GST amount, line total, and relationship to parent invoice.

- **Tax Regulation Document**: Represents Australian tax guidance from ATO sources, with attributes including topic/category, content/rules, effective date, source URL, and relevance to chatbot queries.

- **Spreadsheet Export**: Represents the formatted export of invoice records, with attributes including file path, export timestamp, record count, date range covered, and format type (CSV/XLSX).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can upload an invoice image and view extracted data within 15 seconds for 95% of standard Australian tax invoices
- **SC-002**: Invoice data extraction achieves 90% field accuracy for clearly scanned or photographed invoices (all required fields extracted correctly without user correction)
- **SC-003**: Users can complete the full workflow (upload, validate, save) for a single invoice in under 2 minutes
- **SC-004**: System correctly calculates GST amounts for 95% of invoices (within $0.01 due to rounding)
- **SC-005**: 100% of saved invoice records appear in both database and spreadsheet with identical data
- **SC-006**: Chatbot correctly answers 85% of invoice data queries (totals, summaries, searches) on first attempt
- **SC-007**: Chatbot provides accurate Australian tax regulation information that aligns with current ATO guidance for common small business questions
- **SC-008**: System prevents 100% of duplicate invoice entries when the same invoice is uploaded multiple times within 12 months
- **SC-009**: Spreadsheet exports are readable and usable by accountants without formatting corrections in 90% of cases
- **SC-010**: System processes invoice images up to 5MB within 10 seconds, and up to 10MB within 20 seconds
- **SC-011**: Users successfully complete invoice upload and validation without errors or assistance in 80% of cases (task completion rate)
- **SC-012**: Data validation catches 100% of invoices missing required tax fields before allowing save

## Assumptions

1. **Image Quality**: Assumes invoice images are reasonably clear (not heavily damaged, crumpled, or obscured) - standard smartphone photos or scans are acceptable.

2. **Invoice Format**: Assumes most invoices follow common Australian tax invoice layouts with printed text (not primarily handwritten).

3. **User Environment**: Assumes users have access to a computer with sufficient GPU capabilities to run the vision-language model locally.

4. **Internet Access**: Assumes internet access is available for downloading Australian tax regulation documents initially, but system should function offline for invoice processing after initial setup.

5. **Single User**: Assumes the application is primarily for single-user small businesses (not multi-tenant or concurrent multi-user scenarios), though concurrent upload handling should be graceful.

6. **Language**: Assumes invoices are primarily in English, though supplier names and some content may include other languages.

7. **File Storage**: Assumes local file system storage is acceptable for the database and spreadsheet files (not requiring cloud storage or backups initially).

8. **Tax Year**: Assumes current Australian tax regulations apply (GST rate 10%, registration threshold $75,000, record retention 10 years for maximum legal protection).

9. **Spreadsheet Software**: Assumes users have access to common spreadsheet applications (Microsoft Excel, Google Sheets, LibreOffice Calc).

10. **Processing Time**: Processing time will vary based on available GPU hardware and model performance - system is optimized for efficiency but does not enforce a hard time limit.

## Out of Scope

The following are explicitly NOT included in this feature:

1. **Multi-user/Cloud Deployment**: System is designed for single-user local deployment, not multi-tenant cloud hosting
2. **Mobile Application**: No native mobile apps (iOS/Android), only web-based interface
3. **Automated Invoice Retrieval**: No email scanning, automatic downloads from suppliers, or integration with email providers
4. **BAS Lodgment**: No direct integration with ATO systems for Business Activity Statement submission
5. **Payment Processing**: No invoice payment, reminders, or accounts payable functionality
6. **Accounting Software Integration**: No direct integration with Xero, MYOB, QuickBooks, or other accounting platforms
7. **OCR Alternative Upload**: No manual CSV import or batch upload features in MVP
8. **Invoice Generation**: System only processes received invoices, does not create/generate invoices for the business to send
9. **Multi-currency Support**: Assumes all invoices are in AUD (Australian Dollars)
10. **Advanced Reporting**: No dashboards, charts, or advanced analytics beyond basic totals and queries
11. **User Authentication**: No login system or user accounts in initial version (single local user assumed)
12. **Audit Trail**: No detailed change history or audit logging beyond basic timestamps
13. **Backup/Restore**: No automated backup or data recovery features
14. **ABN Lookup Integration**: No real-time ABN validation against the ABR (Australian Business Register) API
15. **Expense Categorization**: No automatic classification of expenses into tax categories (office, travel, etc.)
