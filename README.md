# CWCC-MC

CWCC-MC is a Python web application for marking CWCCC-style multiple-choice answer sheets. It accepts a scanned PDF and a marking scheme, reads A–D bubbles from each page, and produces marked previews, annotated PDFs, analysis files, and a ZIP bundle. The application does not use an LLM.

## Main features

- Upload a multi-page PDF answer sheet through a browser UI.
- Accept marking schemes as JSON, line-based entries such as `1:A` or `Q7 C`, or compact pairs such as `1A 2C`.
- Support up to 100 questions on the supported four-column sheet layout.
- Detect page orientation, skew, shift, scale, and mild perspective changes using printed sheet landmarks.
- Classify answers as correct, wrong, blank, or ambiguous. Ambiguous answers receive no credit.
- Show per-page scores, alignment information, warnings, checks, and image previews.
- Download annotated page PDFs, a combined PDF, and CSV/JSON analysis files in a ZIP archive.
- Expose a health endpoint and optional HTTP Basic password protection.

## Technology stack

- Python 3.10 or newer
- FastAPI and Uvicorn
- Jinja2 for the HTML template
- Pillow and NumPy for image processing
- pypdf for PDF assembly
- `poppler-utils` (`pdftoppm` and `pdfinfo`) for PDF rasterization and page counting
- A small browser UI implemented with HTML, CSS, and JavaScript

## Run locally

Install the system dependency first on Debian or Ubuntu:

```bash
sudo apt-get install -y poppler-utils
```

Create a virtual environment and install the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
```

Start the application:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Open `http://127.0.0.1:8000` in a browser. The upload form expects a scanned PDF of the supported CWCCC-style sheet and a marking scheme. The sheet is designed for input rendered at 150 dpi.

The repository also contains `run.sh`, which creates `.venv` when needed, installs `requirements.txt`, sets the default job directory, and starts Uvicorn with reload enabled. Because the checked-in file is not executable, run it as follows:

```bash
bash run.sh
```

To require a shared password, set the environment variable before starting the server:

```bash
export MARKING_APP_PASSWORD='choose-a-password'
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

The Dockerfile installs `poppler-utils`, installs the Python requirements, and starts Uvicorn on port 8000 by default. The container command uses the `PORT` environment variable when it is set.

## HTTP endpoints

- `GET /` — upload and results UI
- `POST /api/mark` — upload a PDF and marking scheme and queue a job
- `GET /api/jobs/{job_id}` — read job status and scores
- `GET /api/jobs/{job_id}/preview/{page}` — retrieve a marked page preview
- `GET /api/jobs/{job_id}/download` — download the result ZIP
- `GET /health` — health check

## Current limitations

The reader is calibrated for the supported CWCCC-style A–D sheet and its printed geometry. It is not a general-purpose OMR reader. Marking schemes must contain contiguous questions starting at Q1, with answers A–D, and the layout supports at most Q100.

PDF uploads are limited to 80 MB. Processing runs in a background thread inside the web process. Job status is kept in memory and also written to the job directory, so an in-progress job can be lost if the process or host restarts. The UI reports a 45-minute polling timeout.

The repository includes `scripts/smoke_test.py`, but it expects a classroom sample PDF at one of several hard-coded paths. A sample file is not included in this repository, so the test cannot be assumed to run on a fresh checkout without providing that input.

## Security and data handling

Set `MARKING_APP_PASSWORD` before exposing the service beyond a trusted local network. The application uses one shared HTTP Basic password and does not provide user accounts or roles. Put a production deployment behind HTTPS and a suitable reverse proxy.

Uploaded PDFs, intermediate page images, scores, previews, and result archives are stored under `data/jobs` by default, or under the directory named by `MARKING_DATA_DIR`. The application has no built-in retention or cleanup workflow. These files may contain student work and should be protected, retained only as needed, and excluded from version control. The repository currently has no `.gitignore`; add appropriate ignore rules before creating job data in a working copy.

`run.sh` starts Uvicorn with `--reload`, which is intended for development rather than an exposed production service. Review resource limits and storage cleanup before processing sensitive or large batches.
