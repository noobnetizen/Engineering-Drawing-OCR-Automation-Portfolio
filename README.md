# 📐 Engineering Drawing Analysis & OCR Automation Platform


An intelligent Computer Vision-based system that automatically detects engineering drawing views from construction PDFs, extracts individual diagram regions using shape boundary detection, and integrates with OCR pipelines to identify dimensional annotations and export them into structured Excel reports.

---

# 📖 About the Project

Engineering and construction drawings often contain multiple views, diagrams, and dimensional annotations within a single PDF document. Manually extracting dimensions from these drawings is time-consuming and prone to human error.

This project automates the entire workflow by:

* Detecting individual drawing views from PDF documents
* Identifying view boundaries using image processing techniques
* Cropping diagrams accurately based on detected shape outlines
* Preparing cropped views for OCR processing
* Extracting dimensional values from engineering drawings
* Exporting extracted dimensions into structured Excel sheets

The solution significantly reduces manual effort in engineering documentation and drawing analysis workflows.

---

# 🧩 Key Features

✅ Automatic PDF Drawing View Detection

✅ Shape Boundary Detection

✅ Intelligent Diagram Cropping

✅ Multi-View Drawing Segmentation

✅ OCR Integration Pipeline

✅ Dimensional Value Extraction

✅ Automated Excel Report Generation

✅ High-Accuracy Drawing Processing

✅ Batch PDF Processing Support

✅ Engineering Drawing Automation

---

# 🛠️ Tech Stack

## Computer Vision

* OpenCV
* NumPy

## OCR & Text Extraction

* EasyOCR
* Tesseract OCR (Optional)

## PDF Processing

* PyMuPDF (fitz)
* pdf2image
* Pillow

## Data Processing

* Pandas
* OpenPyXL

## Development Tools

* Python
* Jupyter Notebook
* VS Code

## Output Generation

* Excel Automation
* CSV Export

---

# 🧠 Learning Outcomes

Through this project, I gained hands-on experience in:

* Computer Vision Fundamentals
* Image Processing Techniques
* PDF Document Analysis
* Shape Detection Algorithms
* Contour Detection
* OCR Integration
* Data Extraction Pipelines
* Excel Automation
* Engineering Drawing Analysis
* End-to-End Automation Development

---

# 🧰 Installation & Setup

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/Engineering-Drawing-OCR-Automation.git

cd Engineering-Drawing-OCR-Automation
```

## Create Virtual Environment

```bash
python -m venv venv

venv\Scripts\activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Application

```bash
python main.py
```

---

# 📁 Project Structure

```text
Engineering-Drawing-OCR-Automation
│
├── input_pdfs
│   ├── drawing1.pdf
│   └── drawing2.pdf
│
├── cropped_views
│   ├── view_1.png
│   ├── view_2.png
│   └── ...
│
├── ocr_output
│   ├── extracted_dimensions.xlsx
│   └── extracted_dimensions.csv
│
├── src
│   ├── pdf_processor.py
│   ├── boundary_detector.py
│   ├── view_cropper.py
│   ├── ocr_engine.py
│   ├── excel_exporter.py
│   └── utils.py
│
├── assets
│   ├── workflow.png
│   ├── boundary_detection.png
│   ├── cropped_views.png
│   └── excel_output.png
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🔄 Workflow

```text
Construction PDF
        │
        ▼
PDF to Image Conversion
        │
        ▼
Boundary Detection
        │
        ▼
View Segmentation
        │
        ▼
Diagram Cropping
        │
        ▼
OCR Processing
        │
        ▼
Dimension Extraction
        │
        ▼
Excel Report Generation
```

---

# 📊 Output

The system generates:

* Cropped Engineering Drawing Views
* Extracted Dimensional Values
* Structured Excel Reports
* Automated Documentation Outputs

Example Extracted Data:

| Drawing View | Dimension Type | Extracted Value |
| ------------ | -------------- | --------------- |
| View 1       | Length         | 2500            |
| View 2       | Diameter       | 150             |
| View 3       | Radius         | 75              |

---

# 🙌 Contributions

Contributions, issues, and feature requests are welcome! Feel free to fork this repo and submit a pull request.

---

# 🧑‍💻 Developed by

**R.Krishnan**

Machine Learning & Data Analytics Enthusiast

🔗 GitHub: https://github.com/noobnetizen

🔗 LinkedIn: https://www.linkedin.com/in/krishnan-r-8697771b6/

---

⭐ If you found this project useful, consider giving it a star on GitHub.
