# Re-vision: Project Review Conclusions

**Updated:** 2026-12-04  
**Purpose:** Record the current conclusions from reviewing the original repository, proposal draft, open-items list, and project-planning conversation.

## Current direction

The instructor has confirmed that SVM is allowed and that the first proposal draft is acceptable. Earlier advice to replace HOG + SVM with deep-learning models was based on an incorrect assumption and should not guide the project. Keep the original proposal as the working direction unless the instructor later changes or narrows it.

The proposal describes a still-image system that detects cars and pedestrians, returns bounding boxes and class-presence answers, and reports processing time. The later ideas about live video, lane detection, braking zones, and driver alerts are separate extensions; they are not part of the current approved scope unless explicitly added.

## What exists

The original repository contains a working car/no-car crop classifier. It extracts HOG features and trains a linear SVM through OpenCV. On its fixed split, it trained on 840 crops and classified 209 of 210 held-out crops correctly: 109/110 car crops and 100/100 no-car crops.

This is evidence for crop-level car classification only. It does not demonstrate full-image object detection, bounding-box accuracy, pedestrian performance, or real-world road-scene performance. The code does not yet implement the full-frame scan, box filtering, pedestrian classifier, or user-facing proposal demo.

The UIUC car crops are side-view, grayscale, 100×40 images. The repository also identifies a Daimler pedestrian crop dataset, but it does not contain prepared full-scene annotations for both classes. The crop datasets alone do not establish that the proposed full-image system works on representative scenes.

## Main conclusions

1. **The current HOG + SVM direction remains viable.** Treat the 209/210 result as a preliminary baseline and preserve its limitations whenever it is reported.
2. **The proposal and implementation are at different stages.** The proposal describes full-image car and pedestrian detection; the code currently classifies car crops. The next technical milestone should close that gap in small, measurable steps.
3. **Full-frame detection needs more than a crop classifier.** A scanning strategy must locate candidate regions at different positions and sizes, then produce boxes and suppress duplicate detections. These parts should be implemented and explained as the project's own algorithmic work where the instructor's white-box expectations require it.
4. **Data suitability is a major risk.** Side-view car crops and pedestrian crops may be useful for initial classifier experiments, but they do not substitute for representative, labeled full scenes when evaluating localization. Check data terms before using or redistributing any dataset.
5. **Keep scope controlled.** Do not merge lane segmentation, video processing, braking distance, or alerts into the baseline proposal without the instructor's approval. These additions substantially change the data, algorithms, evaluation, and system design.
6. **SVM approval does not answer every compliance question.** Confirm the selected project track, what code must be implemented without library calls, and how the compiled-language or two-language requirement applies. If the selected track has additional deployment, async, security, or load-analysis requirements, record the instructor's exact interpretation.
7. **Handle the student declaration carefully.** The proposal includes a statement that it was written by the student alone, while AI assistance was used during planning and drafting. Confirm the school's AI-use rules and make sure the submitted document and declaration truthfully follow them before signing.

## Recommended work sequence

1. Confirm the track, white-box expectations, language requirement, proposal scope, and accepted data sources with the instructor.
2. Reproduce and document the current car crop baseline, including the pinned environment and the fixed split.
3. Prepare the pedestrian crop experiment if it remains in the approved scope.
4. Build full-frame detection from the approved classifiers; label or obtain representative scenes for validation and final evaluation.
5. Report crop classification separately from full-frame detection. For full scenes, measure box-level precision/recall and localization quality per class, review misses and false detections, and measure processing time on the chosen computer.
6. Add the interface and any optional extensions only after the core detection milestone works.

## Questions still open

- Which project track is formally approved?
- Does the instructor accept OpenCV's HOG and SVM implementations, or must some core component be implemented directly?
- Which part of the scanning, box filtering, or evaluation algorithm must be the student's own white-box implementation?
- Which language solution satisfies the rubric, and where must the compiled or second language be integrated?
- Which full-scene datasets are approved, and what are their use and redistribution conditions?
- Is the 209/210 crop result appropriate to include in the submitted proposal?
- Are video, lane detection, braking-zone logic, and alerts excluded from the first approved version?

## Repository update rules

- Keep conclusions in readable Markdown or the format the user explicitly requests. Do not convert supplied material to JSON or another format.
- When asked to upload a specific artifact, upload it in the requested form without rewriting its contents.
- When replacing conclusions, remove superseded conclusion files as requested. Do not delete proposal drafts, source code, datasets, or other project files as cleanup unless the user names them.
- Before any deletion, identify the exact files affected. This repository was empty when this conclusions file was created, so there were no prior files to remove.
