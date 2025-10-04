# Writing Notes Fast

A Django web application for quickly writing and managing notes.

## Features
- Create, read, update, and delete notes
- Simple and fast note-taking interface
- Organize notes with tags or categories

## Getting Started

### Prerequisites
- Python 3.8+
- Django 4.0+

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd writingNotesfast
   ```

3. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

4. Run migrations:
   ```
   python manage.py migrate
   ```

5. Start the development server:
   ```
   python manage.py runserver
   ```

6. Visit `http://127.0.0.1:8000` in your browser

## Project Structure
```
writingNotesfast/
├── writingNotesfast/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── requirements.txt
└── README.md
```

## Contributing
1. Fork the repository
2. Create a new branch for your feature
3. Commit your changes
4. Push to the branch
5. Create a pull request

## License
This project is licensed under the MIT License.