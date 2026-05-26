**Diet Recommendation System**
A machine learning-based system that generates personalized daily diet plans based on user inputs. Built in Python using Gradient Boosting Regression and content-based filtering.

The user enters their age, gender, height, weight, activity level, weight goal, and any allergens. The system calculates daily calorie needs using BMR (Mifflin–St Jeor) and TDEE formulas, then recommends recipes that match the calorie target. A Gradient Boosting Regression model adjusts calorie targets over time based on user feedback, and a content-based recommender filters out allergens and suggests matching meals.

How to run
# 1. Go into the project folder
cd diet-recommendation-system-main

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate          # macOS / Linux
# venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install pandas numpy scikit-learn

# 4. Run the program
python main.py
The program will then prompt you for your age, height, weight, gender, activity level, weight goal, and allergens — and print a personalized diet plan in the terminal.
