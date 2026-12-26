# Python UI Experiments

Two small desktop experiments in Python.

| File | What it does |
|---|---|
| `UiDesign1.py` | A PyQt5 window with a Browse button for choosing an image |
| `UiDesign1.ui` | The Qt Designer file for that window |
| `autoGUI.py` | Uses PyAutoGUI to read the screen size, type text, move the mouse and click |

```bash
pip install PyQt5 pyautogui
python UiDesign1.py
```

`autoGUI.py` takes control of your mouse and keyboard as soon as it starts, so close anything important first.
