@'
# FreshWise AI

### An Explainable Vegetable Freshness Assessment and Food-Waste-Aware Recipe Recommendation System

## About the Project

FreshWise AI is an AI-powered system designed to help users manage vegetables at home, assess their visible freshness, prioritise vegetables for use, and discover recipes based on available ingredients.

The system combines computer vision, storage guidance, inventory management, and recipe recommendation to encourage better food management and reduce avoidable household food waste.

## Core Features

1. Vegetable Freshness Classification
   - Fresh, Semi-Fresh, and Rotten classification.
   - CNN and MobileNetV2 models.

2. Smart Vegetable Inventory
   - Add, update, and remove vegetables.
   - Track quantities, purchase dates, and storage locations.

3. Storage-Aware Prioritisation
   - Use storage guidance and inventory information.
   - Identify vegetables that should be considered for use first.

4. Recipe Recommendation
   - Recommend recipes based on available ingredients.
   - Display matched ingredients, missing ingredients, and cooking instructions.

5. Food-Waste Analytics
   - Track vegetable usage.
   - Display inventory and food-waste insights.

## Datasets

- AgriFreshNET: Vegetable freshness image classification.
- VegQual: Vegetable defect detection research.
- Indian Recipes Dataset: Recipe recommendation.
- USDA FoodKeeper: Food storage guidance.
- Tomato Shelf-Life Dataset: Supplementary tomato quality analysis.

Raw datasets are not stored in this repository. Refer to the project documentation for dataset sources.

## Technology Stack

- Programming: Python, JavaScript
- Machine Learning: TensorFlow, Scikit-learn
- Backend: FastAPI
- Frontend: React
- Database: Supabase PostgreSQL
- Data Analysis: Pandas, NumPy, Matplotlib

## Project Structure

```text
frontend/       React application
backend/        FastAPI backend
ml/             Machine learning models
data/           Dataset organisation
notebooks/      Data analysis and experiments
docs/           Project documentation