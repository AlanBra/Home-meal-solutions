# Home Meal Solutions 🍳

An AI-powered Streamlit app that helps people cook good meals by analyzing their kitchen inventory and providing personalized meal suggestions and shopping lists.

## Features

- **🏠 Kitchen Scan**: Take pictures of your kitchen, fridge, and spices to identify available ingredients
- **🍽️ Meal Suggestions**: Get personalized meal recommendations based on what you have
- **🛒 Smart Shopping Lists**: Get a complete shopping list for meals you want to prepare, scaled by guest count
- **👨‍🍳 Cooking Instructions**: Step-by-step cooking guidance for your chosen meals
- **🔒 Safety Checks**: Reminders about food storage and kitchen safety

## Installation

1. Clone the repository:
```bash
git clone https://github.com/AlanBra/home-meal-solutions.git
cd home-meal-solutions
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the Streamlit app:
```bash
streamlit run app.py
```

Then open your browser to `http://localhost:8501`

## Project Structure

```
home-meal-solutions/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── README.md          # This file
├── logo.png           # (Optional) Your app logo
└── .gitignore         # Git ignore rules
```

## How It Works

1. **Start**: Choose between scanning your kitchen or starting with a shopping list
2. **Scan**: Upload photos of your kitchen, fridge, and spices
3. **Discover**: The app analyzes your inventory and suggests meals
4. **Shop**: If you want a specific meal, get a scaled shopping list
5. **Cook**: Follow step-by-step instructions with safety reminders

## Technologies Used

- **Streamlit**: Web framework for data apps
- **Python**: Backend logic
- **Pillow**: Image handling

## Future Enhancements

- [ ] AI-powered image recognition for ingredient detection
- [ ] Integration with recipe APIs
- [ ] User accounts and meal history
- [ ] Dietary preference filtering
- [ ] Cost estimation for shopping lists
- [ ] Integration with grocery delivery services

## About

Home Meal Solutions is designed to help people who are not familiar with the kitchen learn how to cook good meals. By analyzing what's in your kitchen, the app suggests meals you can make and provides detailed shopping lists and cooking instructions.

## License

MIT License

## Contact

Created by AlanBra