# Re-vision: Project Review Conclusions

**Updated:** 2026-12-04  
**Purpose:** Record current conclusions from the original repository, proposal, planning notes, and instructor guidance.

## Confirmed so far

- The instructor approved the **machine-learning track**.
- The instructor said **SVM is allowed** and the first proposal draft is acceptable as a direction.
- The project should be **white box**. The student may take inspiration from known methods, but must understand and explain the design and implement the required core work.
- The exact role of SVM within the ML-track requirements, the accepted library boundary, and the final feature scope still need clarification.

Earlier advice to replace HOG + SVM outright with deep-learning models was based on an assumption that the instructor has since corrected. Do not treat that advice as a project decision.

## Current proposal direction

The first proposal describes a still-image system for detecting cars and pedestrians, returning bounding boxes and class-presence answers, and reporting processing time. The proposal is the current accepted starting point.

Later discussions explored live video, lane detection, braking zones, and driver alerts. The student's reply about those ideas was decision-related but did not clearly settle whether to include or exclude them. Keep their status **open** until the student and instructor confirm the scope.

## What exists in the original repository

The repository contains a working car/no-car crop classifier. It extracts HOG features and trains a linear SVM through OpenCV. On its fixed split, it trained on 840 crops and classified 209 of 210 held-out crops correctly: 109/110 car crops and 100/100 no-car crops.

This is evidence for crop-level car classification only. It does not demonstrate full-image object detection, bounding-box accuracy, pedestrian performance, or real-world road-scene performance. The code does not yet implement full-frame scanning, box filtering, a pedestrian classifier, or the proposed user-facing demo.

The UIUC car crops are side-view, grayscale, 100×40 images. The repository also identifies a Daimler pedestrian crop dataset, but it does not contain prepared full-scene annotations for both classes. Crop datasets alone do not establish that the proposed full-image system works on representative scenes.

## Main conclusions

1. **The original HOG + SVM proposal remains a valid starting direction under the instructor's ruling.** The scope still needs to be stated consistently between proposal and implementation.
2. **The proposal and implementation are at different stages.** The proposal describes full-image car and pedestrian detection; the code currently classifies car crops. Close that gap in small, measurable steps.
3. **Full-frame detection needs more than a crop classifier.** A scanning strategy must locate candidate regions at different positions and sizes, then produce boxes and suppress duplicates. These are strong candidates for the project's own white-box work, subject to instructor guidance.
4. **Taking inspiration is compatible with white-box work when the student owns and can explain the implementation.** Use prior methods as references for design choices; do not rely on a copied or opaque end-to-end detector.
5. **Data suitability is a major risk.** Side-view car crops and pedestrian crops may support initial experiments, but do not substitute for representative, labeled full scenes when evaluating localization. Check dataset terms before use or redistribution.
6. **SVM approval does not automatically settle every ML-track requirement.** The written project checklist says to build and train a deep-learning model, while the instructor has said SVM is allowed. Ask how those statements fit together; do not independently override the instructor or assume SVM alone satisfies every written requirement.
7. **The code's use of OpenCV is a separate white-box question.** Approval of SVM as an approach does not necessarily answer whether OpenCV's HOG/SVM implementations may supply the core or which parts must be written by the student.
8. **Other formal requirements remain open.** Confirm the compiled-language or two-integrated-language requirement, any ML deployment/pipeline requirement, and the expected performance/load work for the approved design.
9. **Handle the student declaration carefully.** The proposal includes a statement that it was written by the student alone, while AI assistance was used during planning and drafting. Confirm the school's AI-use rules and ensure the submitted document and declaration truthfully follow them before signing.

## Recommended work sequence

1. Record the instructor's exact interpretation of SVM, the ML-track model requirement, white-box boundaries, languages, and deployment.
2. Reproduce and document the current car crop baseline, including its pinned environment and fixed split.
3. Prepare the pedestrian experiment if it remains in the approved scope.
4. Build full-frame detection from the approved approach; obtain or label representative scenes for validation and final evaluation.
5. Report crop classification separately from full-scene detection. For full scenes, measure localization and per-class precision/recall, review misses and false detections, and measure processing time on the chosen computer.
6. Add any approved video, lane, braking-zone, alert, or interface work only after its place in the scope is clear.

## Questions to resolve

- When the instructor says SVM is allowed in the ML track, does that mean HOG + SVM can be the main model, or does a separate deep-learning model remain required?
- Which core parts may use OpenCV, and which parts (for example, scanning, NMS, training, or evaluation) must be implemented by the student?
- Which language arrangement satisfies the rubric, and where must the second or compiled language be integrated?
- Does the approved ML design require a particular deployment pipeline or multiple outputs?
- Are lane detection, video processing, braking zones, and driver alerts in the approved first version, or are they later ideas?
- Which full-scene datasets are approved, and what are their use and redistribution conditions?
- Is the 209/210 crop result appropriate to include in the submitted proposal?

## Repository update rules

- Keep conclusions in readable Markdown or the format the user explicitly requests. Do not convert supplied material to JSON or another format.
- When asked to upload a specific artifact, upload it in the requested form without rewriting its contents.
- When replacing conclusions, remove superseded conclusion files as requested. Do not delete proposal drafts, source code, datasets, or other project files as cleanup unless the user names them.
- Identify exact files before deleting them. When this file was first created, Re-visionv2 was empty, so there were no prior files to remove.
