# CLAUDE.md

OoDIS (ICRA 2025): scoring programs of the anomaly instance segmentation and
detection benchmark. There is no model in this repository.

## Layout

- `scoring_program/evaluate.py <submission> <labels> <output>`: AP / AP50 with the
  Cityscapes instance evaluator (minimum region 10 pixels). Copies the submission to
  a temporary folder, renames class 1 to 26 (car), writes `scores.txt`. It also
  writes `gtinstances.json` in the labels folder (a cache with absolute paths) and
  `matches.json` in the current folder.
- `scoring_program/evaluate_detection.py`: COCO box metrics and predictions per
  frame. Runs `pip install pycocotools==2.0.7` on import. Needs
  `fishyscapes_label.json`, which is not published.
- `scoring_program/evaluation/`: copy of cityscapesScripts, same matching and AP code.
- `verify_submission.py`: checks a CodaLab zip against `assets/expected_files.txt`.

## Data

Public: instance labels of the 100 FS Lost & Found validation images
(`fs_lost_found_instance.zip`). Private: labels of the 275 + 100 + 412 test images
used in the paper's tables. `evaluate.py` wants a flat folder of
`*_instanceIds.png`; the zip has sub-folders (`docker/prepare_labels.py`).

## Docker

`docker build -t oodis . && docker run --rm oodis` checks the scorers on constructed
cases (CPU). `docker/README.md` explains the optional UGainS inference (GPU).
