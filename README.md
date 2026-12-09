# Smart QA Toolkit V1.0

A starter web app for defect tracking, Pareto analysis, daily trends, and CSV report export.

## Requirements
- Python 3.10 or newer
- Internet access for first-time package installation

## Run on Windows (PowerShell or Command Prompt)

1. Extract this ZIP to a folder.
2. Open a terminal in that folder.
3. Create a virtual environment:

   ```powershell
   py -m venv .venv
   .venv\Scripts\activate
   ```

4. Install packages:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Start the app:

   ```powershell
   streamlit run app.py
   ```

6. The app should open in your browser. If it does not, open the local URL printed in the terminal (usually http://localhost:8501).

## Upload file format
CSV or Excel file with these exact column names:

- Date (example: 2026-10-28)
- Line (example: A)
- Defect (example: Dent)
- Count (whole-number defect count)

A sample file named `sample_defects.csv` is included.

## Current features
- Demo data
- CSV / XLSX upload
- Date filtering
- Total defects, category count, record count, top defect
- Pareto ranking and cumulative percentages
- Daily defect trend
- CSV export

## Limitations
- This is an MVP prototype, not production-ready SaaS.
- No user accounts, database, audit trail, or cloud hosting yet.
- Counts are not the same as defect rate. Add production quantity before calculating defect rate or yield.
- SPC charts need appropriate process measurements/subgroup data and validated control-limit calculations.
- Use fictional or authorized data only. Do not upload confidential employer/customer information.
