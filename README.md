# LithoAI: Drilling Cuttings Classification System

AI-powered lithology identification from images of drilling cuttings. Upload an image and the system classifies it as **limestone**, **sandstone**, or **shale**, shows the probability of each class, and generates a PDF report.

> KFUPM senior design project, Team F005 (PETE · CHE · CS · ISE):
> *Automatic Classification of Drilling Particles Using AI Data-Driven Techniques*

**My role (Manar Alshakhs):** I independently built the AI component of this multidisciplinary project.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Model](#model)
- [Results](#results)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Database](#database)
- [Retraining the Model](#retraining-the-model)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)

## Features

- **Image classification** with confidence level and per-class probabilities
- **Drag-and-drop upload** with image preview
- **Drilling parameters** (optional): depth, weight on bit (WOB), rate of penetration (ROP)
- **Rock reference information:** color, grain size, angularity, and description
- **PDF report** with the sample image, result, parameters, probabilities, and general drilling recommendations
- **User accounts** with registration, login, and logout
- **Classification history** stored per user, with total count and average confidence
- **Response time** shown for each classification

## How It Works

```
Image upload  ->  Flask API  ->  Preprocessing  ->  MobileNetV2 model  ->  Prediction
                                 (RGB, 224x224,                            |
                                  scaled to 0-1)                           v
                     SQLite history  <-  Web interface  <-  Result and probabilities
                                              |
                                              v
                                         PDF report
```

## Model

### Architecture

| Layer | Details |
|---|---|
| Base | MobileNetV2, ImageNet weights, without top layer |
| Pooling | Global average pooling |
| Dense | 256 units, ReLU |
| Dropout | 0.4 |
| Output | 3 units, softmax |

### Training

Training runs in two phases:

| Setting | Phase 1: Feature extraction | Phase 2: Fine-tuning |
|---|---|---|
| Trainable layers | Classification head only | Head and last 50 base layers |
| Maximum epochs | 15 | 10 |
| Learning rate (initial) | 0.0001 | 0.00001 |

- **Optimizer:** Adam
- **Loss:** categorical cross-entropy
- **Batch size:** 32
- **Callbacks:** best-model checkpoint (validation accuracy), early stopping (patience 5), learning-rate reduction on plateau (factor 0.5, patience 3)

### Data

- **Dataset:** 76,495 images, organized into `train`, `val`, and `test` sets
- **Classes:** limestone, sandstone, shale
- **Preprocessing:** resized to 224x224 and pixel values scaled to 0-1
- **Augmentation (training set only):** rotation up to 15°, width and height shifts of 10%, zoom of 10%, horizontal flip

## Results

| Metric | Value |
|---|---|
| Test accuracy | **97.41%** |
| Best validation accuracy | 98.23% |

![Training history](models/training_history.png)

Validation accuracy improved and validation loss decreased after fine-tuning. The training curves fluctuate considerably, likely because of how `steps_per_epoch` interacts with the data generator.

## Tech Stack

| Area | Tools |
|---|---|
| Machine learning | Python, TensorFlow / Keras, MobileNetV2 |
| Image processing | OpenCV, NumPy |
| Backend | Flask, Flask-CORS |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript, html2pdf.js, Font Awesome |

## Project Structure

```
.
├── app.py              Flask server, authentication, and prediction API
├── database.py         SQLite schema and data access
├── preprocess.py       Dataset preprocessing
├── train_model.py      Model training and evaluation
├── index.html          Classification page
├── login.html          Login and sign-up page
├── script.js           Front-end logic and PDF report
├── style.css           Styles for the classification page
├── requirements.txt    Python dependencies
└── models/
    ├── rock_classifier.h5
    └── training_history.png
```

## Getting Started

### Prerequisites

- Python 3.11 (developed with 3.11.9)
- The trained model at `models/rock_classifier.h5`

### Installation

From the project folder:

```bash
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
```

### Configuration

Set `DB_PATH` in `database.py` to a location on your machine.

### Run

```bash
python app.py
```

Open http://127.0.0.1:5000

## Usage

1. Create an account and log in.
2. Upload an image of a rock sample.
3. Optionally enter depth, WOB, and ROP.
4. Click **Run Classification**.
5. Review the result and download the PDF report.

## API Reference

| Method | Endpoint | Description | Login required |
|---|---|---|---|
| POST | `/api/register` | Create an account | No |
| POST | `/api/login` | Log in | No |
| POST | `/api/logout` | Log out | No |
| GET | `/api/check_auth` | Check the current session | No |
| POST | `/predict` | Classify an image | Yes |
| POST | `/api/save_classification` | Save a result | Yes |
| GET | `/api/user_stats` | User statistics | Yes |
| GET | `/api/user_history` | Last 50 classifications | Yes |
| GET | `/api/export_user_data` | All of the user's classifications | Yes |
| GET | `/health` | Server status | No |

`/predict` accepts `multipart/form-data` with an `image` file (PNG, JPG, JPEG, BMP, TIF) and optional `depth`, `wob`, and `rop` fields.

## Database

| Table | Contents |
|---|---|
| `users` | Username, email, hashed password, creation date |
| `classifications` | Result, confidence, rock properties, drilling parameters, response time |
| `batch_jobs` | Reserved for batch processing (not used by the web app yet) |

## Retraining the Model

The dataset is not included in this repository.

1. Arrange it as `train/`, `val/`, and `test/` folders, each containing `limestone/`, `sandstone/`, and `shale/`.
2. Update the paths at the top of `preprocess.py` and `train_model.py`.
3. Run:

```bash
pip install matplotlib tqdm scipy
python preprocess.py
python train_model.py
```

## Limitations

- The model predicts the rock type only; rock properties and recommendations are general reference text.
- Drilling parameters are included in the report but do not affect the prediction.
- This is an academic prototype supporting three rock types.

## Future Improvements

- Add a confusion matrix, precision, and recall for each class
- Validate on images from independent samples
- Flag low-confidence predictions for expert review
- Strengthen security: environment-based secret key and salted password hashing
- Replace machine-specific paths with relative paths
