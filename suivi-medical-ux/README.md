# Medical task tracking and healthcare UX/UI analysis

**What it does:** a desktop app to track a patient's medical tasks: add a task, mark it as done, delete it, save and load the list as JSON.

- `v1_suivi_actions_medicales.py`: the basic version.
- `v2_analyse_ux_sante.py`: the version redesigned with healthcare UX/UI principles:
  - colour coding (blue for neutral actions, green for "done", red for "delete");
  - empty input rejected, message when no task is selected;
  - **confirmation before deleting**;
  - feedback message after saving.

  The "To do / Done" filter is in the interface but not yet connected to the list.

**Technologies:** Python, PyQt6 (QMainWindow, QListWidget, QComboBox, QMessageBox, Qt style sheets), JSON.

**How to run:**
```bash
pip install -r requirements.txt
python v1_suivi_actions_medicales.py
python v2_analyse_ux_sante.py
```
The save files (`actions.json`, `suivi_medical.json`) are created in the current directory.
