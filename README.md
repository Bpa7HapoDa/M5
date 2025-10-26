/api/v1/categories/
/api/v1/categories/<id>/
/api/v1/products/<id>/
/api/v1/reviews/
/api/v1/reviews/<id>/

python -m venv venv
source venv/Scripts/activate 
pip install -r requirements.txt

python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser

python manage.py runserver

/admin/
