# Weather App

A simple Flask web application that allows users to enter a city name and displays the current weather with icons.

## Setup

1. Clone or download this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
4. Replace `'YOUR_API_KEY'` in `Weather.py` with your actual API key.
5. Run the app: `python Weather.py`
6. Open your browser to `http://127.0.0.1:5000/`

## Usage

- Enter a city name in the input field.
- Click "Get Weather" to fetch and display the current weather.
- The app shows temperature in Celsius, description, and a weather icon.

## Troubleshooting

- If you get "City not found", check the city name spelling.
- Ensure your API key is valid and has not exceeded the free tier limits.
- Make sure you have an internet connection for API calls.