# Waiting room: MVP and MVVM

**What it does:** an app to manage the patients in a waiting room (name, age, reason for visit), with add, remove and input validation. The same app is written with two architectures, to compare them:

- `mvp/`: **Model-View-Presenter**. The view is passive: `PatientPresenter` connects the buttons, validates the data and updates the view.
- `mvvm/`: **Model-View-ViewModel**. `PatientViewModel` emits Qt signals (`patients_changed`, `message_changed`) that the view subscribes to.

The model (`Patient`, `PatientRepository`) is the same in both versions.

**Technologies:** Python, PyQt6 (widgets, signals/slots), MVP and MVVM architecture patterns.

**How to run:**
```bash
pip install -r requirements.txt
cd mvp
python main.py
```
For the MVVM version, run `python main.py` from the `mvvm/` folder.
