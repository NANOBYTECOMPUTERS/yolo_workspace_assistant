## YOLO Workspace Assistant

Use the Tkinter assistant to turn an image folder into an Ultralytics YOLO
dataset with pseudo-labels from an existing detector:

```powershell
python training/yolo_workspace_assistant.py
```

The assistant creates `images/train`, `images/val`, `images/test`,
`labels/train`, `labels/val`, `labels/test`, a `data.yaml`, and a
`pseudo_label_manifest.csv`. Leave class names blank to preserve the detector's
class names, or enable single-class output if you intentionally want all
selected detections collapsed into one class.
