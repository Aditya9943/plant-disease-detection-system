# Plant Disease Detection System

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Status](https://img.shields.io/badge/Status-Prototype-green)

## Overview

A web-based agricultural decision-support prototype that uses a convolutional neural network (CNN) to classify plant leaf images into 39 categories. The Flask application connects image uploads, model inference and CSV-based disease information and supplement suggestions.

## Key features

- Plant leaf image upload through a web interface.
- Image resizing to 224 × 224 pixels and tensor conversion.
- CNN inference using pretrained PyTorch model weights.
- Disease descriptions, prevention information and supplement lookup.
- Documented user interfaces, system design and testing.

## Technology stack

| Component | Technology |
| --- | --- |
| Backend | Python, Flask |
| Deep learning | PyTorch, CNN, TorchVision |
| Image processing | Pillow |
| Data processing | NumPy, Pandas |
| Information storage | CSV files |
| Web interface | HTML, CSS, JavaScript (documented) |

## Prediction workflow

```mermaid
flowchart TD
    A[Upload leaf image] --> B[Flask backend]
    B --> C[Resize to 224 x 224 and convert to tensor]
    C --> D[PyTorch CNN inference]
    D --> E[Select highest-scoring class]
    E --> F[Retrieve disease and supplement data from CSV]
    F --> G[Render prediction result]
```

## CNN architecture

The appendix defines four convolutional blocks with 32, 64, 128 and 256 channels, ReLU activation, batch normalization and max pooling. Dense layers with dropout produce scores for 39 categories. The application loads `plant_disease_model_1_latest.pt` and selects the highest-scoring class using NumPy argmax.

## Application screenshots

Images below are extracted from the project report.

### Home page
![Home page](screenshots/home-page.png)

### AI engine and image upload
![AI engine](screenshots/ai-engine.png)

### Disease prediction
![Prediction result](screenshots/prediction-result.png)

[Supplement recommendations](screenshots/recommendations.png) · [Supplements page](screenshots/supplements.png)

## Testing and reported results

| Metric | Reported value |
| --- | --- |
| Model accuracy | Approximately 95% |
| Prediction latency | Under 1 second |
| Output categories | 39 |
| Documented test cases | 25, marked Pass in the report |

The report describes unit, integration, system, model, API, UI, performance and user acceptance testing. Results are reported by the project documentation and have not been independently reproduced.

## Documentation

- [Complete technical project report (PDF)](docs/Plant_Disease_Detection_Project_Report.pdf)
- [System architecture](architecture/system-architecture.png)
- [Context DFD](architecture/context-dfd.png)
- [Level 1 DFD](architecture/level-1-dfd.png)
- [Dataset diagram](architecture/dataset-diagram.png)
- [Activity diagram](architecture/activity-diagram.png)
- [Sequence diagram](architecture/sequence-diagram.png)
- [Documented test cases](tests/test-cases.pdf)

## Scope and limitations

This is a documentation-first repository, not a runnable distribution. The report includes source code excerpts; full application files, model weights and datasets are not included. Authentication and database designs are documented but not established by the included Flask code. TensorFlow/Keras and OpenCV are mentioned in the narrative but not confirmed by the code appendix. The prototype is not a validated agricultural diagnostic service.

## Future enhancements

- Cloud deployment and scalable inference.
- Mobile application and live camera detection.
- IoT-based crop monitoring.
- Expanded datasets and advanced model architectures.
- Multilingual and offline support.

## Author

Aditya Pandurang Patil — 2026 project portfolio.
