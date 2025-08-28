# Tiny Matchup

A fun and educational web application that helps toddlers learn to recognize and match images with their corresponding silhouettes. The game presents real images from Unsplash and challenges players to match them with simplified silhouette representations.

## Features

- Interactive image matching game
- Real images from Unsplash API
- AI-generated silhouettes using OpenAI's DALL-E
- Simple and intuitive interface
- Configurable categories for different learning themes

## Prerequisites

- Python 3.x
- pip (Python package installer)
- Unsplash API key
- OpenAI API key

## Installation

1. Clone the repository:
```bash
git clone [repository-url]
cd tiny_matchup
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows, use: venv\Scripts\activate
```

3. Install the required dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.flaskenv` file in the root directory with the following environment variables:

FLASK_APP=app.py
FLASK_DEBUG=1
APP_USERNAME=your_username
APP_PASSWORD=your_password
UNSPLASH_API_KEY=your_unsplash_api_key
OPENAI_API_KEY=your_openai_api_key

## Usage

1. Start the Flask application:
```bash
python app.py
```

2. Open your web browser and navigate to `http://localhost:5000`

3. To configure the game categories:
   - Visit `http://localhost:5000/setup`
   - Enter your username and password
   - Select three categories for the game
   - The application will automatically fetch images and generate silhouettes

4. Play the game:
   - Visit `http://localhost:5000/play`
   - Match the displayed image with the correct silhouette
   - Get instant feedback on your answers

## Project Structure

tiny_matchup/
├── app.py # Main application file
├── requirements.txt # Python dependencies
├── .flaskenv # Environment variables
├── config/ # Configuration and image storage
│ ├── images/ # Downloaded images
│ ├── sillouettes/ # Generated silhouettes
│ └── selected_categories.json
├── static/ # Static files for web interface
│ ├── images/ # Served images
│ └── sillouettes/ # Served silhouettes
└── templates/ # HTML templates

## Dependencies

- Flask: Web framework
- requests: HTTP library for API calls
- python-dotenv: Environment variable management
- Flask-HTTPAuth: Basic authentication

## API Integration

The application uses two external APIs:
- Unsplash API: For fetching real images
- OpenAI DALL-E API: For generating silhouette images

## Security

- Basic authentication is implemented for the setup page
- API keys should be kept secure and not committed to version control
- Environment variables are used for sensitive information