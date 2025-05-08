
# Creating an Endpoint in Django REST Framework (DRF)

To create an endpoint in a Django REST Framework (DRF) project, follow these steps:

---

## 0. Find Which App to Work on

Every React project has multiple apps inside it. In our case these are `accounts, api, foods` and `project` holds setup for the whole project. In this example we will work on `foods`.

```
/backend
  /accounts
    ...
    views.py
    urls.py
  /api
    ...
    views.py
    urls.py
  /foods
    ...
    views.py
    urls.py
  /project
    settings.py
    urls.py
    wsgi.py
    asgi.py
  manage.py
```

## 1. Write the Endpoint in `views.py`

Create a view that inherits from `APIView`. Define HTTP method handlers (`get`, `post`, etc.) as methods.

```python
from django.shortcuts import render
from rest_framework.response import Response
from rest_framework.views import APIView
from foods.models import FoodEntry
from rest_framework.permissions import IsAuthenticated, AllowAny

class FoodCatalog(APIView):
    permission_classes = [AllowAny]

    def get(self, request):
        """
        GET /foods
        Fetch and return a list of all food entries in the system.
        """

        return Response(
            [
                {
                    "name": "Apple",
                    "category": "Fruit",
                    "servingSize": 100,
                    "caloriesPerServing": 52,
                    "proteinContent": 0.3,
                    "fatContent": 0.2,
                    "carbohydrateContent": 14,
                    "allergens": [],
                    "dietaryOptions": ["Vegan", "Vegetarian"],
                    "nutritionScore": 95,
                    "imageUrl": "",
                },
                {
                    "name": "Chicken Breast",
                    "category": "Meat",
                    "servingSize": 100,
                    "caloriesPerServing": 165,
                    "proteinContent": 31,
                    "fatContent": 3.6,
                    "carbohydrateContent": 0,
                    "allergens": [],
                    "dietaryOptions": ["Paleo"],
                    "nutritionScore": 85,
                    "imageUrl": "",
                },
            ]
        )
```

---

## 2. Set `permission_classes`

Use the `permission_classes` attribute to define access control.

```python
permission_classes = [AllowAny]  # or [IsAuthenticated]
```

This ensures security and proper access control for your API.

---

## 3. Add the Endpoint's URL in the App's `urls.py`

Map the view to a route in your Django app's `urls.py` file (e.g., inside the `foods` app):

```python
from django.urls import path
from .views import FoodCatalog

urlpatterns = [
    path("get_foods", FoodCatalog.as_view(), name="get_foods"),
]
```

---

## 4. Include the App's URLs in the Project's `urls.py`

In your project's main `urls.py`, the app’s URLs is included under a path prefix, such as `foods/'.

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/", include("api.urls")),
    path("users/", include("accounts.urls")),
    path("users/", include("django.contrib.auth.urls")),
    path("foods/", include("foods.urls")),
]
```

This means the full URL path to your endpoint will be:

```
http://localhost:8081/foods/get_foods
```

The URL must include the app name (`foods/`) because all app-level URLs are merged into the main project under their designated path prefixes.

---

## 5. Test the Endpoint

Start the Django server and test the endpoint using `curl` or a browser.

```bash
curl http://localhost:8081/foods/get_foods
```

If running inside a container, ensure the correct port mapping is applied (e.g., `-p 8081:8081`).

