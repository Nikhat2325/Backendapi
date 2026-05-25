# Django Backend API Project

This is a simple Backend API project built using Django.

## Features

- GET API
- POST API
- JSON Response
- Validation
- API Testing using Thunder Client

---

## Technologies Used

- Python
- Django
- JSON
- Thunder Client

---

## Project Structure

backendapi/
│
├── backendapi/
│
├── apilogic/
│   ├── views.py
│   ├── urls.py
│
├── manage.py

---

## API Endpoint

```bash
http://127.0.0.1:8000/students/
```

---

## GET Request

Returns all students data.

Example Response:

```json
[
   {
      "name":"Mithra",
      "email":"mithra@gmail.com"
   }
]
```

---

## POST Request

Add new student data.

Example Request:

```json
{
   "name":"Mithra",
   "email":"mithra@gmail.com"
}
```

---

## Validation

Checks:
- Empty name
- Empty email

---

## How to Run Project

### Install Django

```bash
pip install django
```

### Run Server

```bash
python manage.py runserver
```

---

## What I Learned

- Backend API development
- GET and POST methods
- JSON Response
- Validation
- API Testing
- URL Routing in Django

---

## Author

Mithra Tarvin
