## <a href="README.md"><img src="https://readme-typing-svg.demolab.com?font=Josefin+Sans&size=40&duration=3000&pause=500&color=360672&background=263F6800&center=true&vCenter=true&repeat=true&width=550&lines=Web+Project+-+Journey+Journal;" alt="..." /></a>


## Frontend:
TypeScript, HTML, CSS, Framework Angular 

## Backend: 
Python, Framework Django 

## Getting Started

The Django backend is in [Backend/journey_journal_back](Backend/journey_journal_back/). The Angular frontend is in [Frontend/journey_journal_front](Frontend/journey_journal_front/).

Clone the repository and enter its root directory. Create a Python virtual environment and install the backend dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r Backend/requirements.txt
```

On Windows, activate the environment with `venv\Scripts\activate.bat`.

### Backend

```bash
cd Backend/journey_journal_back
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Frontend

Open another terminal at the repository root:

```bash
cd Frontend/journey_journal_front
npm ci
npm start
```

## Usage:
Once both the backend and frontend are up and running, you can access the web application by navigating to http://localhost:4200 in your web browser.

The application provides the following functionality:

   Browse vouchers by category.
   View details of a specific voucher.
   Add vouchers to the shopping cart.
   Checkout and purchase vouchers.
   View purchase history.
   Add comments to vouchers.
    
## API Endpoints:
The application provides the following API endpoints:

    /vouchers/ - List all vouchers or create a new voucher.
    /vouchers/:id/ - Retrieve, update or delete a specific voucher.
    /categories/ - List all categories or create a new category.
    /categories/:id/ - Retrieve, update or delete a specific category.
    /comments/ - List all comments or create a new comment.
    /comments/:id/ - Retrieve, update or delete a specific comment.
    /api/auth/token/ - Obtain an authentication token.
    /api/auth/token/refresh/ - Refresh an authentication token.
    
## Contributing:
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License
This project is licensed under the MIT License - see the `LICENSE` file for details.
