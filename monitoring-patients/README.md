# Patient monitoring system

**What it does:** the app reads the file `data/patients.txt` (format `ID:1234;NAME:Doe;HR:85;TEMP:37.2;STATUS:OK`) and creates one `Patient` object per line. It updates each patient's status, then shows the critical patients (heart rate > 100 bpm or temperature > 38.5 °C) and how many there are. If a line is malformed or the file is missing, an error dialog appears.

MVC layout:
- `model.py`: `Patient` class;
- `utils.py`: file parsing with a regular expression, `InvalidPatientDataError` exception;
- `controller.py`: data processing;
- `view.py`: graphical interface;
- `main.py`: entry point.

**Technologies:** Python, PyQt5, `re` module, custom exceptions, MVC architecture.

**How to run:**
```bash
pip install -r requirements.txt
python main.py
```
Then click "Analyser" (Analyse).
