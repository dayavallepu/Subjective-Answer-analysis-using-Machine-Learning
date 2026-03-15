# Subjective Answer Analysis using Machine Learning

This project implements an Automated Short Answer Grading (ASAG) system that uses machine learning to evaluate and score subjective student answers. The system consists of three main components: data preprocessing and model training (Backend), a web-based user interface (Frontend), and evaluation notebooks.

## Project Overview

The system analyzes student answers against reference answers and questions to provide automated grading with scores, letter grades, and descriptive feedback. It uses advanced natural language processing techniques and deep learning models to understand semantic similarity and content quality.

## Components

### 1. Backend (Model Training & Evaluation)
Located in the `BACKEND/` directory, this component handles:
- Data preprocessing and feature engineering
- Model training using the ASAG2024 dataset
- Evaluation and performance analysis
- Model serialization for deployment

**Key Files:**
- `CODE.IPYNB`: Main implementation notebook for the complete backend system
- `answer-evaluation.ipynb`: Answer evaluation and testing notebook
- `ASAG2024_*.xlsx`: Training, validation, and test datasets
- Various analysis folders containing results and visualizations

### 2. Frontend (Web Application)
Located in the `Frontend/` directory, this is a Flask-based web application that provides:
- User registration and authentication
- Answer submission and scoring interface
- Dashboard with statistics and history
- API endpoints for programmatic access

**Key Files:**
- `app.py`: Main Flask application
- `models.py`: Database models and ML model definitions
- `utils.py`: Utility functions including the ASAG predictor
- `templates/`: HTML templates for the web interface
- `best_asag_model.pt`: Pre-trained machine learning model

### 3. Evaluation Notebooks
- `answer-evaluation2.ipynb`: Additional evaluation and analysis notebook

## Features

- **Automated Grading**: AI-powered scoring of subjective answers
- **User Management**: Secure user registration and login system
- **Web Interface**: Intuitive dashboard for answer submission and results
- **API Access**: RESTful API for integration with other systems
- **Performance Analytics**: Detailed statistics and grading history
- **Model Evaluation**: Comprehensive analysis of model performance

## Installation

### Prerequisites
- Python 3.8+
- PyTorch
- Flask
- Required libraries (see requirements.txt)

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dayavallepu/Subjective-Answer-analysis-using-Machine-Learning.git
   cd Subjective-Answer-analysis-using-Machine-Learning/CODE
   ```

2. **Backend Setup:**
   ```bash
   cd BACKEND
   # Install dependencies and run notebooks for model training
   pip install -r requirements.txt
   # Execute the notebooks to train/evaluate models
   ```

3. **Frontend Setup:**
   ```bash
   cd ../Frontend
   pip install -r requirements.txt
   ```

4. **Database Initialization:**
   ```bash
   python app.py  # This will create the database on first run
   ```

5. **Run the Application:**
   ```bash
   python app.py
   ```
   The application will be available at `http://localhost:5000`.

## Usage

### Web Interface
1. Register a new account or log in
2. Navigate to the prediction page
3. Enter the question, reference answer, and student answer
4. Submit for automated grading
5. View results, scores, and feedback

### API Usage
```bash
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is machine learning?",
    "reference_answer": "Machine learning is a subset of AI...",
    "student_answer": "ML is a type of AI..."
  }'
```

## Dataset

The system uses the ASAG2024 dataset, which includes:
- Training set: For model training
- Validation set: For hyperparameter tuning
- Test set: For final evaluation

## Model Architecture

The system employs deep learning models for semantic similarity assessment, combining:
- Transformer-based encoders for text understanding
- Similarity metrics for answer comparison
- Regression models for score prediction

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Quadratic Weighted Kappa
- Accuracy on grade classification

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- ASAG2024 dataset providers
- Research community for baseline models and techniques
- Open-source libraries and frameworks used
