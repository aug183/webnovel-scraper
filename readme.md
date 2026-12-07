# Web Novel Scraper — Docker Setup & Usage

This repository uses Docker to run the Python scraping scripts (`requests` and `beautifulsoup4`) without needing to install Python or manage dependencies locally.

The Docker image is built **once** globally on your machine and can be reused across any number of cloned folders. All generated files (`.txt`, `.xhtml`, and `.jpg`) are saved directly into the root folder of the cloned repository.

---

## Prerequisites
* [Docker Desktop](https://docker.com) installed and running.

---

## 1. Initial Setup (One-Time Only)
You only need to build the Docker image **once** on your computer. After building it, every future clone of this repository will automatically reuse it.

1. Open your terminal (PowerShell, Command Prompt, Bash, or Zsh) inside the root folder of this repository.
2. Build the global Docker image:
   ```bash
   docker build -t webnovel-scraper .
   ```

---

## 2. Configure Your Novel Details
Before running the scripts in a newly cloned folder, update the configuration variables inside the Python files:

1. **`Step 1.py`:** Update the **web novel URL** and the **chapter numbers**.
2. **`Step 2.py`:** Update the **chapter numbers**.
3. **`Replace.py`:** Update the **chapter numbers**.

*(Note: Because your local folder is mounted live into the container, you do not need to rebuild the Docker image after editing these values.)*

---

## 3. Running the Scripts
Navigate into the root folder of your cloned repository and run the scripts in order using `docker compose`:

1. **Run `Step 1.py` (default script):**
   ```bash
   docker compose run --rm scraper
   ```
   *(Or explicitly: `docker compose run --rm scraper "Step 1.py"`)*

2. **Run `Step 2.py`:**
   ```bash
   docker compose run --rm scraper "Step 2.py"
   ```

3. **Run `Replace.py`:**
   ```bash
   docker compose run --rm scraper Replace.py
   ```

*(Note: Quotes around `"Step 1.py"` and `"Step 2.py"` are required because the filenames contain spaces.)*

### Where Output Files Go
Because `docker-compose.yml` mounts your current directory (`.:/webnovel-scraper`) into the container, all generated `.txt`, `.xhtml`, and `.jpg` files will appear directly in your current repository root folder.

---

## 4. Updating Code vs. Dependencies
* **Editing Python scripts (`.py`):** You do **not** need to rebuild the Docker image. Changes to URLs, chapter numbers, or scraping logic apply immediately on the next `docker compose run`.
* **Adding new libraries (`requirements.txt`):** If you add a new package to `requirements.txt`, rebuild the global image once so all clones receive the update:
  ```bash
  docker build -t webnovel-scraper .
  ```

---

## Project Files Overview
* `Dockerfile` — Defines the Python 3.12 environment (`/webnovel-scraper`) and installs packages from `requirements.txt`.
* `docker-compose.yml` — Links your current folder to `/webnovel-scraper` and reuses the pre-built `webnovel-scraper` image.
* `requirements.txt` — Lists required Python packages (`requests`, `beautifulsoup4`).
* `Step 1.py`, `Step 2.py`, `Replace.py` — The scraping and formatting scripts.
* `.dockerignore` / `.gitignore` — Prevents scraped `.txt`, `.xhtml`, and `.jpg` files from cluttering Git commits or Docker builds.
