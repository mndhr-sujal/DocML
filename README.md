# DocML

An offline document handling desktop application that converts scanned documents, PDFs, and images into editable HTML/PDF files while preserving their original layout, along with built-in file compression, format conversion, and local Q&A. This application uses PaddleOCR (`PP-StructureV3`), `pikepdf`, `pypandoc`, vector embeddings, and local LLMs using `llama-cpp-python` for document processing and RAG based chat.

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Architecture](#architecture)
* [Prerequisites](#prerequisites)
* [Installation](#installation)
* [Usage](#usage)
* [Project Structure](#project-structure)
* [How It Works](#how-it-works)
* [Screenshots](#screenshots)

## Overview

This application combines OCR, layout reconstruction, compression, compression, and a local RAG pipeline that:

* Accepts documents using drag-and-drop or file explorer
* Detects document layouts, tables, formulas, and bilingual text (English and Nepali)
* Reconstructs processed documents into editable HTML with print-to-PDF support
* Compresses large PDFs and converts files between common formats
* Indexes document chunks in a local vector database (ChromaDB)
* Answers natural-language queries based on uploaded document

All processing runs locally on your machine to ensure privacy.

## Features

* **Bilingual OCR**: Recognizes printed and handwritten text in English and Nepali
* **Layout Reconstruction**: Detects spatial coordinates of texts, figures and rebuilds editable HTML with print-to-PDF support
* **Table and Formula Recognition**: Detects and structures tables and mathematical formulas with toggleable options
* **File Compression**: Reduces PDF file sizes locally
* **Format Conversion**: Converts between common document and image formats (JPEG, PNG, BMP, TIFF, WebP, PDF, HTML, DOCX, Markdown)
* **Local RAG Chatbot** : Embeds document chunks, stores them in ChromaDB and runs offline inference.
* **Cross-Platform Desktop UI**: Three-pane Flutter interface with dark/light modes and recent files history

## Architecture

```text
Document Upload (PDF / Image)
    ↓
[Flutter Desktop UI] (LeftSidebar, CenterPanel, RightChat)
    ↓
[FastAPI Backend] (Local HTTP Bridge)
    ↓
├── [OCR] (PP-StructureV3 → reconstruct.py)
├── [Compression] (pikepdf → compress.py)
├── [Conversion] (pypandoc → convert.py)
└── [Local RAG] (multilingual-e5-base → ChromaDB → llama-cpp-python → Qwen2.5-3B)
    ↓
Query Reply
```

## Prerequisites

* **Python 3.12**
* **Flutter SDK**
* **Local Models**:
  * `PP-StructureV3` / `PP-DocLayout_plus-L` / `devanagari_PP-OCRv5_mobile_rec`
  * `multilingual-e5-base` (for embeddings)
  * `Qwen2.5-3B-Instruct` (for chat)

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/mndhr-sujal/DocML.git
cd DocML
```

### 2. Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

Install Python backend dependencies and fetch flutter packages:

```bash
pip install -r requirements.txt
flutter pub get
```

### 4. Download Local Models

```bash
python lib/download_models.py
```

Note: You can skip this step and directly download models from UI.

## Usage

### Launch Application

Start Flutter desktop application:

```bash
flutter run
```

### Upload Document

Drag and drop a file onto center canvas, or click to browse using file explorer.

### Run Operations

Once uploaded, choose an action:

* **Compress**: Optimize and reduce file size of large PDFs
* **File Format**: Select a target format from dropdown to convert file
* **OCR**: Run bilingual OCR (toggle Table or Formula recognition as needed)
* **Doc Assistant**: Upload document in right chat panel to index it and ask questions

## Project Structure

```
DocML/
├── lib/
│   ├── main.dart
│   ├── pages/
│   │   └── home_page.dart      # Divides app into three-pane layout
│   ├── widgets/
│   │   ├── left_sidebar.dart   # Recent files list and theme toggle
│   │   ├── center_panel.dart   # Upload, ocr, compress, convert buttons
│   │   └── right_chat.dart     # Chat panel
│   ├── services/
│   │   └── ai_backend_service.dart  # Starts and monitors embedding and chat service
│   ├── message/
│   │   └── chat_message.dart   # Chat message model
│   ├── ocr.py                  # Invokes PP-StructureV3
│   ├── reconstruct.py          # Spatial coordinate to HTML reconstruction
│   ├── convert.py              # File format conversion (pypandoc)
│   ├── compress.py             # PDF/file compression (pikepdf)
│   ├── chatbot.py              # Local RAG pipeline and ChromaDB queries
│   ├── download_models.py      # Helper script to fetch local models
│   └── PP-StructureV3.yaml     # Pipeline configuration
├── docs/
│   └── screenshots/            # Application screenshots for README
├── requirements.txt            # Python dependencies
└── README.md                   # This file
```

## How It Works

### 1. Layout Detection and OCR (`ocr.py`)

* Runs `PP-DocLayout_plus-L` to detect document regions (text blocks, titles, tables, figures, formulas)
* Performs bilingual English and Nepali text recognition using `PP-StructureV3` and `devanagari_PP-OCRv5_mobile_rec`
* Detects table structures and mathematical formulas when enabled

### 2. Layout Reconstruction (`reconstruct.py`)

* Maps absolute coordinates from PP-StructureV3 output into relative HTML layout coordinates
* Generates an editable HTML file preserving the original visual arrangement along with print-to-PDF support

### 3. Compression and Conversion (`compress.py`, `convert.py`)

* Compresses PDFs by reducing size of embedded images with `pikepdf`
* Converts files across supported document and image formats with `pypandoc`

### 4. Local RAG Chatbot (`chatbot.py`)

* Splits document text into chunks and creates 768-dimensional embeddings using `multilingual-e5-base`
* Stores embeddings locally in ChromaDB for fast similarity search
* Retrieves top matching chunks and generates query reply offline using `Qwen2.5-3B-Instruct` in `llama-cpp-python`

## Screenshots

### Themes

<table>
<tr>
<th>Dark Mode</th>
<th>Light Mode</th>
</tr>
<tr>
<td><img src="screenshots/dark_mode.png" width="100%"></td>
<td><img src="screenshots/light_mode.png" width="100%"></td>
</tr>
</table>

### Document Upload Interface

<table>
<tr>
<th>Drag and Drop Upload</th>
<th>File Explorer Upload</th>
</tr>
<tr>
<td><img src="screenshots/upload_1.png" width="100%"></td>
<td><img src="screenshots/upload_2.png" width="100%"></td>
</tr>
</table>

### File Compression and Conversion Interface

<table>
<tr>
<th>File Compression</th>
<th>File Conversion</th>
</tr>
<tr>
<td><img src="screenshots/compression.png" width="100%"></td>
<td><img src="screenshots/conversion.png" width="100%"></td>
</tr>
</table>

### Chatbot Interface
<p align="center">
<img src="screenshots/chat.png" width="100%">
</p>

### Bilingual OCR and Layout Reconstruction
**English Document (Converted vs. Original)**
<p align="center">
<img src="screenshots/eng_ocr.png" width="100%">
</p>

**Nepali Document**
<table>
<tr>
<th>Original</th>
<th>Converted</th>
</tr>
<tr>
<td><img src="screenshots/nep_ocr_1.png" width="100%"></td>
<td><img src="screenshots/nep_ocr_2.png" width="100%"></td>
</tr>
</table>
