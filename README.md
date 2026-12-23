## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sirdurden/Spotify-Music-Genre-Classification.git
cd Spotify-Music-Genre-Classification
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Alternatively, open the project folder in Visual Studio Code and run the notebook using the Jupyter extension.

## Dataset

The Spotify 114K Songs Dataset is not included in this repository. Download the dataset separately and place `dataset.csv` inside the `data/` directory.

Expected project structure:

```text
spotifymusicgenreclassification/
├── data/
│   └── dataset.csv
├── notebooks/
│   └── 01_data_preprocessing.ipynb
├── output/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```
