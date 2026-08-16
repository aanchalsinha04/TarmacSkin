# TarmacSkin 2.0 – Pavement Health Monitoring System

> An intelligent pavement monitoring system designed to assess pavement health using sensor-based data and machine learning.

**Status:** Prototype
**Project Type:** Group Project | IEM-UEM
**Focus:** IoT | Data Processing | Machine Learning

## About the Project

TarmacSkin 2.0 is a smart pavement health monitoring system designed to detect and assess changes in pavement condition using sensor-generated data.

The system combines physical sensing and machine learning to collect pavement response data, process the collected signals, and predict pavement health conditions.

The project aims to support **data-driven pavement monitoring** and help identify potential pavement deterioration before it becomes a major maintenance issue.

## System Overview

The system uses multiple sensing components to capture different aspects of pavement response:

* **ADXL355 Accelerometer** – Captures vibration and acceleration responses from the pavement.
* **Load Cell** – Measures load-related responses during testing.
* **Piezoelectric Actuator** – Applies controlled excitation to the pavement structure.
* **Machine Learning Model** – Uses collected and processed data to assess pavement health.

### Overall Workflow

Pavement Testing
      ↓
Sensor Data Collection
      ↓
Data Preprocessing
      ↓
Feature Preparation
      ↓
Machine Learning Model
      ↓
Pavement Health Prediction


## Machine Learning Approach

The collected sensor data is processed and prepared for machine learning.

**XGBoost** is used as the primary machine learning algorithm for pavement health prediction.

The ML workflow includes:

* Collection of sensor-generated pavement data
* Data cleaning and preprocessing
* Preparation of relevant features
* Training the machine learning model
* Evaluating the model's predictions
* Using the trained model to assess pavement health

## My Contribution

My primary contribution to TarmacSkin 2.0 focused on the **data processing and machine learning pipeline**.

I worked on:

* Collecting sensor-generated data during pavement testing
* Organizing and preparing the collected datasets
* Data cleaning and preprocessing
* Preparing the processed data for machine learning
* Contributing to the overall pavement health prediction workflow

##  Technologies & Components

### Hardware

* ADXL355 Accelerometer
* Load Cell
* Piezoelectric Actuator

### Machine Learning & Data Processing

* Python
* XGBoost
* Data preprocessing
* Feature preparation
* Sensor data analysis

## Project Status

TarmacSkin 2.0 is an academic prototype developed as part of a group project at IEM-UEM.

The project demonstrates how sensor-generated pavement response data can be combined with machine learning to support intelligent pavement health monitoring.

## License

This project is licensed under the MIT License.
