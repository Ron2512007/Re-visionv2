# Project Proposal Template — Re-Vision

> Working outline for completing the official project proposal form. Replace bracketed prompts with confirmed information. Keep planned work distinct from work already implemented. The proposal is not the final project book.

## 1. פרטים כלליים — General details

- **Project title (Hebrew):** [Choose a concise title]
- **Project title (English, if requested):** [Optional]
- **Institution code:** [Fill in]
- **College name:** [Fill in]
- **Student name and ID:** [Fill in]
- **Project supervisor:** [Fill in]
- **Track coordinator:** [Fill in]
- **Project track:** Machine learning
- **Submission date:** [Confirm with coordinator]

## 2. הגדרת הבעיה האלגוריתמית — Algorithmic problem

Describe the problem and the computational challenges. Do not explain the implementation as a settled solution in this section.

**Problem statement:**  
Given [recorded dash-camera video / live camera video — choose], the system is intended to identify the road/lane area and cars and pedestrians that may be relevant to the vehicle.

**Input:**  
[Describe the video source, frame format/resolution, and operating conditions.]

**Desired output:**  
[Describe the lane/road region, object classes and locations, and any alert information.]

**Algorithmic challenges:**  
- Lane boundaries may be unclear because of lighting, shadows, road markings, curves, or occlusion.
- Cars and pedestrians appear at different sizes, positions, and viewpoints.
- The system must limit missed detections and false alerts while processing video at an acceptable speed.
- [Add other challenges supported by the project scope.]

**Alert condition to define with the supervisor:**  
What does “inside the approximately 2 m zone” mean? Specify the reference point or boundary, how distance will be measured or estimated, and how the condition will be checked against labeled/ground-truth data.

**Relevant algorithm families to discuss:**  
[Briefly name lane/road-region detection and object-detection approaches. Explain their relevance without giving implementation steps here.]

## 3. תיאור הפרויקט — Project description

Describe the intended system in plain language:

> The project will develop a [recorded-video / live-video] system that processes road scenes, identifies a lane or road region, detects cars and pedestrians, and [shows boxes / raises an alert when the confirmed condition is met]. The system is intended for [demo user/context]. It will be evaluated using [briefly describe the planned evaluation].

**Scope included:** [List the features that belong in the approved project.]  
**Out of scope for the first version:** [For example, vehicle braking control or braking-distance advice.]

## 4. רקע תיאורטי — Theoretical background

Summarize the ideas needed to understand the problem and the selected approach:

- Image frames, pixels, coordinates, and video processing.
- Lane/road-region detection and object detection.
- Deep neural networks relevant to the selected model.
- Training concepts: forward propagation, loss calculation, backpropagation, and parameter updates.
- Evaluation concepts for lane/object detection and alerts.
- [Add other directly relevant topics.]

## 5. אלגוריתמים רלוונטיים ונימוק — Relevant algorithms and rationale

Compare suitable approaches and explain the selection:

| Approach | What it can contribute | Strengths | Limitations for this project |
|---|---|---|---|
| Lane/road-region methods | [Fill in] | [Fill in] | [Fill in] |
| Deep-learning object detection | [Fill in] | [Fill in] | [Fill in] |
| HOG + linear SVM baseline | Existing crop-classification reference, if retained | [Fill in] | Crop classification alone does not provide lane detection, full-scene boxes, or distance |
| Other candidate | [Fill in] | [Fill in] | [Fill in] |

**Proposed approach:** [State the supervisor-approved approach and why it fits the problem and ML-track requirements.]  
**Current status:** A car-only HOG/SVM crop classifier exists. State separately which planned components are not implemented yet.

## 6. הליכים עיקריים בפתרון בעיה בטכנולוגיות הנדסה מתקדמות — Main engineering processes

At a high level, describe applicable engineering work:

1. [Study and compare relevant approaches.]
2. [Design the system layers and component boundaries.]
3. [Implement and integrate the approved components.]
4. [Measure processing performance and refine the system.]

## 7. הליכים עיקריים בתחום למידת מכונה — Main machine-learning processes

Describe the ML lifecycle required for this project:

1. **Collect, prepare, and analyze data:** [Sources, labels, preprocessing, and train/validation/test split.]
2. **Check data reliability and bias:** [Coverage of lighting, weather, road types, object size, and other relevant conditions.]
3. **Build and train the deep-learning model:** [Model family and training plan, once approved.]
4. **Tune and monitor:** [Parameters, callbacks, monitoring metrics, and reasons for the choices.]
5. **Analyze errors and evaluate:** [Missed detections, false detections, lane errors, and incorrect alerts.]
6. **Deployment:** [Describe how the components will run and exchange data/results across the required architecture.]

Keep this section at proposal level; detailed code, final results, and completed experiments belong in later documentation.

## 8. תיאור טכנולוגיה הנדסה — Engineering technology and architecture

- **Interface layer:** [How a user selects/plays a video and views detections/alerts.]
- **Logic layer:** [High-level responsibilities.]
- **Data layer:** [Datasets, annotations, model files, settings, and results.]
- **Languages and frameworks:** [Fill in after supervisor approval.]
- **Machine roles:** [Describe the training machine and demo machine, if both are used.]
- **Connection/pipeline:** [Explain what data or outputs pass between machines and how. Separate training and demo roles alone may not demonstrate a connected pipeline; confirm the expected architecture.]
- **Performance/load considerations:** [Video resolution, processing speed, and any concurrent users relevant to the system.]

## 9. הליכים בתחום מערכות הפעלה/רשתות/תקשורת/אבטחת מידע — Systems, networking, and security

[Describe only the parts that apply to the approved system: operating-system processes, network communication, data protection, access control, and threat considerations. If a two-machine deployment is used, describe the relevant connection.]

## 10. תיאור פרוטוקולי תקשורת — Communication protocols

[If components communicate across a network, name the proposed protocol and payload at a high level, and explain why it fits. If there is no network communication, confirm with the supervisor how this form field should be completed.]

## 11. מסד נתונים / נתונים — Database and datasets

| Data source | Intended use | Labels/annotations available | Status and terms |
|---|---|---|---|
| UIUC car crops | Existing crop-level car/no-car baseline | Car/no-car crop labels | Available locally; not full road-scene detection data |
| Daimler pedestrian data | Possible pedestrian-classification data | [Verify labels and format] | Archive is present; use and terms need checking |
| Lane/road-scene dataset | Lane-region development/evaluation | [Need lane annotations] | To be selected |
| Full-scene car/pedestrian data | Object-detection evaluation | [Need bounding boxes and classes] | To be selected |
| Distance/alert ground truth | Validate the approximately 2 m condition | [Specify source/measurement] | To be defined |

**Storage/database plan:** [Describe where videos, labels, trained models, settings, and results will be stored. Name a database only if the system needs one.]

## 12. מדדי הצלחה והערכה — Success measures and evaluation

Define the evaluation before final testing:

- **Object detection:** [Precision, recall, F1, and box overlap/IoU threshold.]
- **Lane-region detection:** [Metric or review method.]
- **Alert condition:** [How the 2 m rule will be labeled and measured; false-alert and missed-alert rates.]
- **Video performance:** [Processing-time measure, video resolution, and demo hardware.]
- **Test split:** Keep related frames from the same video/scene in one split to reduce leakage.
- **Targets:** [Set numeric goals after a representative benchmark and supervisor agreement.]

## 13. פיתוחים עתידיים — Future development

[List optional extensions outside the first approved scope, such as estimating braking distance from vehicle speed. Avoid making future work sound like a current requirement.]

## 14. לוחות זמנים — Timetable

| Stage | Planned work | Start | End |
|---|---|---|---|
| 1 | Confirm scope, model, architecture, and data sources | [Date] | [Date] |
| 2 | Collect/prepare and label data | [Date] | [Date] |
| 3 | Implement lane and detection components | [Date] | [Date] |
| 4 | Integrate video flow and alert logic | [Date] | [Date] |
| 5 | Evaluate, analyze errors, and refine | [Date] | [Date] |
| 6 | Prepare documentation and demonstration | [Date] | [Date] |

## 15. מנחים וחתימות — Supervisor details and signatures

- **Project supervisor:** [Name and required details]
- **Track coordinator:** [Name and required details]
- **Student signature:** [Required]
- **Supervisor signature:** [Required]
- **Coordinator signature:** [Required]
- **Other declaration/approval pages:** [Confirm required pages with the coordinator]

## Decisions to confirm before finalizing

- Whether the approved ML model will be deep learning; how HOG + SVM fits as a baseline.
- Whether input is recorded or live dash-camera video.
- Exact meaning and validation method for the approximately 2 m alert zone.
- Data sources with lane annotations, full-scene object boxes, and distance labels.
- How the required deployment architecture connects its components/machines.
- Required technology choices, communication protocols, numeric goals, and submission date.
