<p align="center">
  <p align="center">
    <a href="https://justdjango.com/?utm_source=github&utm_medium=logo" target="_blank">
      <img src="https://assets.justdjango.com/static/branding/logo.svg" alt="JustDjango" height="72">
    </a>
  </p>
  <p align="center">
    The Definitive Django Learning Platform.
  </p>
</p>

# Django React Ecommerce Project

This is a Django and React ecommerce project that allows users to create accounts, add items to their cart, and purchase items using Stripe.

## Features

- User authentication and registration
- Product catalog with categories
- Shopping cart functionality
- Stripe payment integration
- Responsive design with React frontend
- Django REST API backend

## Project Structure

```
react_web/
├── core/                 # Django app for core functionality
├── home/                 # Django app for home and settings
├── src/                  # React frontend source code
├── public/               # React public assets
├── manage.py            # Django management script
├── requirements.txt     # Python dependencies
└── package.json         # Node.js dependencies
```

## Setup Instructions

### Backend (Django)

1. Install Python dependencies:
```bash
pip install -r requirements.txt
```

2. Run Django migrations:
```bash
python manage.py migrate
```

3. Start Django development server:
```bash
python manage.py runserver 8000
```

### Frontend (React)

1. Install Node.js dependencies:
```bash
npm install
```

2. Start React development server:
```bash
npm start
```

## Development Workflow

- Backend runs on: http://localhost:8000
- Frontend runs on: http://localhost:3000
- API endpoints are available at: http://localhost:8000/api/

## Technologies Used

- **Backend**: Django 2.2.13, Django REST Framework
- **Frontend**: React 16.8.6, Redux, Semantic UI
- **Database**: SQLite (development)
- **Payment**: Stripe
- **Authentication**: Django Allauth

## Contributing

This project is maintained by [Your Name]. Feel free to submit issues and pull requests.

## License

This project is open source and available under the [MIT License](LICENSE).
