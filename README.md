CareLoop – Machine Learning Based Adaptive Routine System

CareLoop is a Machine Learning-powered adaptive routine management system that analyzes user behavioral datasets (sleep, physical activity, and task completion) and automatically adjusts routine plans to maintain stability and well-being.

The system detects disruptions in daily patterns and intelligently modifies activity levels and focus areas based on data-driven predictions.

Project Overview

CareLoop takes structured daily behavioral data as input and:

Detects whether a routine is stable or disrupted

Identifies patterns such as low sleep or low activity

Uses ML-based prediction to classify routine state

Automatically adapts the weekly plan

Provides explainable feedback messages

This simulates how AI can assist in personal wellness monitoring and adaptive planning.

Input Dataset

The model processes structured data such as:

Sleep hours

Step count

Missed actions

Example:

Day	Sleep	Steps	Missed_Actions
1	7	8000	0
6	2	3000	2
7	1	1000	1
System Workflow

Load behavioral dataset

Preprocess features

Run ML model prediction

Classify routine as Stable or Disrupted

Trigger adaptation if needed

Update weekly plan

Adaptive Logic

Initial Plan:

{'activity_level': 'moderate', 'focus': 'balanced'}


If disruption is detected:

Activity level → reduced (e.g., light)

Focus → shifted to routine_stability

Feedback message → generated with reason

Example Output:

[ADAPTATION] Triggered on Day6
Reason: Severely low sleep (2h) & Multiple missed actions

Final Plan:
{'activity_level': 'light', 'focus': 'routine_stability'}

Features

ML-based routine classification

Dataset-driven evaluation

Automatic adaptive planning

Explainable output reasoning

Weekly simulation processing

Tech Stack

Python 3.12

Pandas

NumPy

Scikit-learn

Project Structure
careloop/
│
├── agents/
├── data/
├── run_demo.py
└── README.md

How to Run
git clone https://github.com/dbharath1/careloop.git
cd careloop
pip install -r requirements.txt
python run_demo.py

Applications

Smart wellness tracking

AI-based behavior monitoring

Adaptive health planning systems

Wearable data analysis platforms

Future Enhancements

Real-time wearable integration

Deep learning-based behavior modeling

Web dashboard interface

Reinforcement learning optimization
