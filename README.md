Django project 'shop_api' with app 'product'.

Endpoints (using DRF router):
- List categories:    GET /api/v1/categories/
- Retrieve category:  GET /api/v1/categories/<id>/
- List products:      GET /api/v1/products/
- Retrieve product:   GET /api/v1/products/<id>/
- List reviews:       GET /api/v1/reviews/
- Retrieve review:    GET /api/v1/reviews/<id>/

To run:
1. Create virtualenv and install requirements:
   python -m venv venv
   source venv/bin/activate   (or venv\Scripts\activate on Windows)
   pip install -r requirements.txt

2. Apply migrations and create superuser:
   python manage.py migrate
   python manage.py createsuperuser

3. Run server:
   python manage.py runserver

Admin is available at /admin/
