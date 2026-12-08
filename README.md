# Harry Potter Text Mining 

## Project Overview

### Project Objective

The objective of this project is to investigate the emotional and semantic dynamics of character relationships throughout the seven books of the Harry Potter series using text mining and natural language processing (NLP) methods.

### Research Methods

*To be completed during the project.*

### Dataset

The project uses a dataset containing the English texts of all seven Harry Potter books, organized by books and chapters, along with sentiment and emotion lexicons.

Source: [Harry Potter Data](https://github.com/gastonstat/harry-potter-data)

### Author Contributions

*To be completed during the project.*

---

## Getting Started

### 1. Clone the repository

Clone the repository and open the project directory in your IDE.

### 2. Create a virtual environment

Create a local Python virtual environment in the root directory of the project:

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

Install all required Python packages:

```bash
python -m pip install -r requirements.txt
```

### 5. Download the dataset

Download the dataset from the [Harry Potter Data repository](https://github.com/gastonstat/harry-potter-data) and place the CSV file in the `data/raw/` directory.

### 6. Configure Jupyter Notebook

Select the Python interpreter from the `.venv` directory as your Jupyter Notebook kernel.

You are now ready to work on the project!

### Updating dependencies

If new Python packages are required, install them in the virtual environment and update the dependencies file:

```bash
python -m pip freeze > requirements.txt
```

After pulling changes from the repository, update your local dependencies:

```bash
python -m pip install -r requirements.txt
```

**Note:** Do not commit the virtual environment to the repository.