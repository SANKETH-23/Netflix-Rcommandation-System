# Netflix Recommendation System

Small Flask app that recommends Netflix titles based on TF-IDF similarity of genre+description.

How to run locally

1. Create a virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Start the app:

```powershell
python app.py
```

Open http://127.0.0.1:5000/ in your browser.

Files
- `app.py` — Flask app
- `netflix_titles.csv` — dataset (not included here)
- `templates/index.html` — UI
- `static/style.css` — styles

License: MIT (add your preferred license)
