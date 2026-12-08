\# EduOS — OCR and Question Generation



\## Project Overview



An independent local Python implementation for extracting educational content from PDFs and scanned pages and generating draft questions through rule-based text processing.



\## Project Objectives



\- Support Standards 9–12.

\- Support English, Hindi and Gujarati.

\- Extract selectable text from PDF documents.

\- Perform OCR on scanned or garbled pages.

\- Generate questions from definitions and explicit question-and-answer content.

\- Preserve source filename, physical page number and answer provenance.

\- Record extraction and question-generation issues.

\- Produce reproducible outputs.



\## Technology Stack



\- Python 3.12

\- pypdf

\- pypdfium2

\- Pillow

\- tesserocr

\- pytest

\- Tesseract language packs: eng, hin, guj



\## Development Environment



| Component | Version |

|---|---|

| Operating system | Windows |

| Python | 3.12.10 |

| pip | 25.0.1 |

| Git | 2.52.0.windows.1 |



\## Environment Setup



Clone the repository:



```cmd

git clone https://github.com/mihir-132/eduos-ocr-mihir.git

cd eduos-ocr-mihir

```



Create and activate a Python 3.12 virtual environment:



```cmd

py -3.12 -m venv .venv

.venv\\Scripts\\activate.bat

```



Verify the environment:



```cmd

python --version

python -c "import sys; print(sys.executable)"

python -m pip --version

python -c "import sys; print(sys.prefix != sys.base\_prefix)"

```



Dependency installation instructions will be added after successful verification.



\## Planned Project Structure



```text

eduos-ocr-mihir/

├── eduos/

│   ├── \_\_init\_\_.py

│   ├── intake.py

│   ├── extractor.py

│   ├── ocr.py

│   ├── language.py

│   ├── page\_data.py

│   ├── issues.py

│   ├── questions.py

│   ├── exports.py

│   └── cli.py

├── tests/

├── inputs/

├── outputs/

├── reports/

├── tessdata/

├── .venv/

├── .gitignore

├── README.md

└── requirements.txt

```



This structure is provisional and will be implemented incrementally.



\## Expected Output Files



\- `pages.json`

\- `draft\_questions.csv`

\- `issues.csv`



\## Development Progress



\### Phase 1 — Requirements and Planning



\- \[x] Review task requirements

\- \[x] Design provisional architecture

\- \[x] Identify required technologies

\- \[x] Plan implementation and testing



\### Phase 2 — Environment Setup



\- \[x] Verify existing Python installations

\- \[x] Install Python 3.12

\- \[x] Create and verify isolated virtual environment

\- \[x] Verify Git installation

\- \[x] Initialize local Git repository

\- \[x] Configure and verify GitHub remote access

\- \[ ] Push initial project files

\- \[ ] Install required dependencies

\- \[ ] Configure Tesseract

\- \[ ] Download language packs

\- \[ ] Verify multilingual OCR

\- \[ ] Pin dependency versions



\### Phase 3 — Implementation



\- \[ ] PDF intake

\- \[ ] Text extraction

\- \[ ] OCR fallback

\- \[ ] Page JSON generation

\- \[ ] Issue tracking

\- \[ ] Draft question generation

\- \[ ] CSV exports



\### Phase 4 — Testing



\- \[ ] Selectable PDF tests

\- \[ ] Multilingual scanned PDF tests

\- \[ ] Answer provenance tests

\- \[ ] Duplicate detection tests

\- \[ ] Reproducibility verification

\- \[ ] Evaluation and failure reporting



\### Phase 5 — Final Submission



\- \[ ] Complete documentation

\- \[ ] Prepare evaluation outputs

\- \[ ] Record unresolved issues

\- \[ ] Verify reproducible installation and execution

\- \[ ] Submit repository and final reports



\## Current Limitations



\- Application implementation has not started.

\- Required Python libraries have not yet been installed.

\- OCR functionality has not been verified.

\- Shared output schemas and run settings are pending confirmation.

\- Evaluation input files have not yet been received.

\- No application tests have been executed.



\## Version Control



Development will follow incremental implementation with meaningful Git commits after verified milestones.



Confidential inputs, generated outputs, virtual environments and downloaded OCR models are excluded from version control by default.

