# AI Document Reading & Verification Automation

An AI-powered document reading and information extraction automation system built using **n8n and Google Gemini AI**.

The system accepts PDF documents and image files, extracts their information, analyzes the content using AI, generates a structured HTML report, and automatically sends the report through Gmail.

## 🚀 Features

- **PDF Document Reading** – Extracts text and information from PDF files.
- **Image Document Analysis** – Reads JPG, JPEG and PNG images using Gemini AI.
- **AI-Powered Information Extraction** – Identifies document types and extracts relevant details.
- **Messy Document Handling** – Processes documents with irregular layouts, tables and formatting.
- **Structured Report Generation** – Converts extracted information into a professional HTML report.
- **Table Formatting** – Organizes extracted tabular information into readable tables.
- **Progress Analytics** – Generates visual progress indicators when relevant percentage data is available.
- **Automated Email Delivery** – Sends the generated report to the user's email address using Gmail.

## 🛠️ Technologies Used

- n8n – Workflow Automation
- Google Gemini AI – Document Analysis
- Gmail – Automated Email Delivery
- JavaScript – Data Processing and HTML Generation
- HTML & CSS – Professional Report Design

## ⚙️ Workflow Architecture

```text
        Document Upload Form
                 |
                 v
             IF Condition
             /         \
            /           \
       PDF File       Image File
          |               |
          v               v
    Extract From File  Analyze Document
          |               |
          +-------+-------+
                  |
                  v
               AI Agent
                  |
                  v
          JavaScript Code
                  |
                  v
          HTML Report
                  |
                  v
             Form Ending
                  |
                  v
          Gmail Automation
                  |
                  v
          Email Report Sent
```

## 📂 Supported File Formats

| File Type | Supported Formats |
|---|---|
| PDF | .pdf |
| Images | .jpg, .jpeg, .png |

## 🔄 How It Works

1. The user uploads a PDF or image through the form.
2. The workflow identifies the uploaded file type.
3. PDF files are processed using Extract From File.
4. Image files are analyzed using Google Gemini AI.
5. The AI Agent extracts and organizes the available information.
6. JavaScript processes the AI output.
7. HTML and CSS generate a professional report.
8. Gmail automatically sends the report to the submitted email address.

## 🔧 Setup Instructions

### 1. Install n8n

Install and run n8n locally or use a hosted n8n instance.

### 2. Configure Google Gemini

- Create a Gemini API key.
- Connect Google Gemini credentials in n8n.
- Add the Gemini Chat Model to the AI Agent.

### 3. Configure Gmail

- Connect your Gmail account in n8n.
- Configure the Send a Message node.
- Set the recipient email using the form submission email field.

### 4. Import Workflow

- Download the workflow JSON file from this repository.
- Open your n8n dashboard.
- Select Import from File.
- Upload the workflow JSON.
- Configure the required credentials.

### 5. Activate Workflow

Activate the workflow and use the production form URL to upload documents.

## 📊 Expected Output

The system generates a structured document report containing information such as:

- Document type
- Names and contact details
- Dates and reference numbers
- Financial information
- Tables and records
- Project details
- Status and progress information
- Other available document information

The extracted information depends on the uploaded document.

## 🔐 Security

- Keep API keys and credentials private.
- Never upload `.env` files or API secrets to GitHub.
- Configure credentials securely inside n8n.
- Restrict access to uploaded documents and generated reports.

## 🎯 Project Objective

The main objective is to automate document reading, information extraction and report delivery using AI and workflow automation.

This project reduces manual document-reading effort and makes information extraction faster and more organized.

## 👩‍💻 Author

**Lasya**

AI & Automation Project

---

⭐ If you find this project useful, consider giving the repository a star!
