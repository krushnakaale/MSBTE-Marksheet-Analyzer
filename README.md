<div align="center">

# MSBTE Marksheet Analyzer

**Convert MSBTE marksheet PDFs into structured Excel reports.**

A Python and Flask project for extracting student details from text-based MSBTE marksheets, processing multiple PDF files, and exporting the results as an Excel workbook.

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1.1-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Pandas](https://img.shields.io/badge/Pandas-2.3.1-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![PDFMiner](https://img.shields.io/badge/PDFMiner.six-PDF_Parsing-0A66C2?style=for-the-badge)](https://github.com/pdfminer/pdfminer.six)

[![View Source](https://img.shields.io/badge/View_Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale/MSBTE-Marksheet-Analyzer)
[![Report Issue](https://img.shields.io/badge/Report_Issue-Issues-D73A49?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale/MSBTE-Marksheet-Analyzer/issues)

</div>

---

## Overview

**MSBTE Marksheet Analyzer** is a web-based PDF-to-Excel utility for Maharashtra State Board of Technical Education (MSBTE) marksheets. It uses PDFMiner to extract document text, Python regular expressions to identify student and examination information, and Pandas to produce an Excel workbook.

The project is intended to reduce repetitive manual data entry when processing marksheets in a supported format. Parsing depends on the underlying PDF text and layout; **results should be checked against the original marksheets before official use**.

### Highlights

- **Multiple PDF uploads:** Select one or more marksheet PDFs in a single session.
- **Structured extraction:** Parse candidate student details, enrollment and seat numbers, examination, semester, marks and credits.
- **Result categorization:** Apply the percentage-based classification defined in the application's Python code.
- **Excel output:** Create an `output.xlsx` report with one row per successfully processed PDF.
- **Browser workflow:** Navigate from the landing page to upload and download screens.
- **Local processing:** Run the Flask application on your computer.

## Screenshots

The following screenshots are included in this repository.

<table>
  <tr>
    <td align="center" width="33%"><strong>Home</strong></td>
    <td align="center" width="33%"><strong>Upload</strong></td>
    <td align="center" width="33%"><strong>Download</strong></td>
  </tr>
  <tr>
    <td><img src="Static/Images/home.png" alt="MSBTE Marksheet Analyzer home page" width="300"></td>
    <td><img src="Static/Images/upload.png" alt="PDF upload page" width="300"></td>
    <td><img src="Static/Images/download.png" alt="Excel download page" width="300"></td>
  </tr>
</table>

## How it works

```text
Select PDF marksheets
        |
        v
Upload via Flask form
        |
        v
Extract PDF text (PDFMiner)
        |
        v
Parse student and result fields
        |
        v
Build and sort data (Pandas)
        |
        v
Generate output.xlsx
        |
        v
Download Excel report
```

### Extracted fields

| Excel column | Description |
| --- | --- |
| Student Name | Name matched from the marksheet text |
| Enrollment No | Student enrollment number |
| Examination | Examination session |
| Seat No | Examination seat number |
| Semester | Semester identified in the PDF |
| Percentage | Parsed percentage when available; cleared for a below-40 result |
| Gain Marks | Marks value extracted from the PDF layout |
| Total Marks | Total marks extracted from the PDF layout |
| Total Credits | Credits value extracted from the PDF layout |
| Student Year | First, Second or Third Year based on semester |
| Result | Classification calculated by the project |

> **Extraction limitation:** The parser uses regular expressions and fixed line offsets. It is designed for particular text-based marksheet layouts, not every MSBTE PDF format. Missing matches may appear as `N/A`. Scanned-image PDFs may require OCR, which is not part of the active extraction path.

### Result classification in the current code

| Parsed percentage | Label |
| --- | --- |
| Below 40% | `FAIL` |
| 40% to below 45% | `PASS` |
| 45% to below 60% | `SECOND CLASS` |
| 60% to below 75% | `FIRST CLASS` |
| 75% and above | `FIRST CLASS DIST` |

These are **the application's implemented thresholds**, not a guarantee of current official MSBTE grading rules. Independently verify grades and eligibility against board records.

## Getting started

### Prerequisites

- Python 3 and pip installed
- Git (optional, for cloning)
- Text-based MSBTE marksheet PDFs that you are authorized to process

The repository pins dependencies in `requirements.txt`. For the best compatibility, use a Python environment that supports those pinned package versions; Python 3.11 is a reasonable starting point.

### 1. Clone the project

```bash
git clone https://github.com/krushnakaale/MSBTE-Marksheet-Analyzer.git
cd MSBTE-Marksheet-Analyzer
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the Flask application

```bash
python App/app.py
```

Open **http://127.0.0.1:5000** in your browser. Navigate to **Upload**, select PDF marksheets, and submit the form. The app displays a page with a link to download the generated `output.xlsx` file.

> **Development note:** The current entry point starts Flask with debug mode enabled and binds to `0.0.0.0`. Run it only in a trusted local development environment. Do not expose this development server publicly.

## Usage

1. Open the application's home page and select the upload workflow.
2. Choose one or more supported PDF marksheets.
3. Submit the files. The server extracts the available text and builds an Excel report.
4. Select **Download Excel** to save the result.
5. Review all extracted details against the original PDFs before using the workbook.

**Output behavior:** Rows are sorted in descending order by the available `Percentage` and `Gain Marks` columns. The current implementation writes a fixed filename, `output.xlsx`, for each processed batch.

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Landing page |
| `GET` | `/upload` | PDF upload form |
| `POST` | `/upload` | Accept PDF uploads and create Excel output |
| `GET` | `/download/<filename>` | Send a generated file for download |
| `GET` | `/test` | Developer-only sample-processing route; requires an existing `App/uploads/result.pdf` |

The application uses HTML page responses for the upload and download workflow; it is **not a documented JSON upload API**.

## Tech stack

| Area | Technology |
| --- | --- |
| Backend | Python, Flask |
| PDF text extraction | PDFMiner.six |
| Parsing | Python regular expressions |
| Data processing and Excel | Pandas, openpyxl |
| Interface | HTML, CSS, JavaScript |
| Dependencies | `requirements.txt` |

## Project layout

```text
MSBTE-Marksheet-Analyzer/
├── App/
│   ├── app.py
│   └── templates/
│       ├── home.html
│       ├── upload.html
│       └── download.html
├── Static/
│   └── Images/
│       ├── home.png
│       ├── upload.png
│       └── download.png
├── Uploads/
├── tests/
│   └── test_app.py
├── requirements.txt
├── vercel.json
└── README.md
```

**Note:** The tracked `Uploads/` folder is separate from the runtime `App/uploads/` directory created by the current code. The existing `vercel.json` uses a lowercase `app/app.py` path while the tracked source directory is `App/`; deployment configuration may require adjustment on case-sensitive systems. Neither is changed by this documentation update.

## Current limitations and responsible use

- Only the **`.pdf` filename extension** is checked; the current implementation does not thoroughly validate PDF content.
- Documents are processed with a text extractor. Image-only scans and different marksheet layouts may produce incomplete results or errors.
- Percentage and mark extraction rely on positional assumptions, so accuracy must be verified manually.
- Uploaded PDFs are deleted after successful processing, but extracted text and the generated workbook are written to the server's local runtime directory. The same output filename is reused.
- The project does not currently implement user authentication or per-user isolation for downloads. **Do not upload private student data to an untrusted or publicly exposed instance.**
- The repository contains example PDF files. Treat student records as sensitive and share only files you are authorized to distribute.
- The `tests/test_app.py` file contains a separate demonstration Flask implementation and does not constitute an automated verification of the production `App/app.py` routes.

## About the Developer

**Krushna Kale — Software Developer & Technology Enthusiast**

I am passionate about building practical software solutions that simplify everyday workflows through programming, automation, and thoughtful application design.

I developed MSBTE Marksheet Analyzer to explore PDF data extraction, structured data processing, and web application development while addressing the challenge of repetitive academic data entry.

**Areas of interest:** Python development · Web applications · Automation · Data processing

Explore my portfolio and GitHub repositories to discover more of my projects, technical interests, and ongoing learning.

### Connect with me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/krushnakaale)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/krushnakaale/)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=vercel&logoColor=white)](https://krushnakaale.vercel.app/)

</div>

---

<div align="center">
<sub>Developed by <a href="https://github.com/krushnakaale">Krushna Kale</a> · Educational and portfolio project</sub>
</div>
