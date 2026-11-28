# Store Inventory API

A Django REST API for managing an online store's **inventory and suppliers**.

## Endpoints

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | List all routes |
| `GET` | `/api/inventory_list/` | All inventory items |
| `GET` | `/api/supplier_list/` | All suppliers |
| `POST` | `/api/add_inventory_item/` | Add an item |
| `POST` | `/api/add_supplier/` | Add a supplier |
| `PUT` | `/api/update_inventory_item/<id>` | Update an item |
| `PUT` | `/api/update_supplier/<id>` | Update a supplier |
| `DELETE` | `/api/delete_inventory_item/<id>` | Delete an item |
| `DELETE` | `/api/delete_supplier/<id>` | Delete a supplier |

Inventory items have a name, item ID, description, price, supplier and date added.

Full API documentation is in `ONLINE STORE APPLICATION PROGRAMMING INTERFACE DOCUMENTATION.docx`.

## Stack

Python · Django 4.1 · Django REST Framework · MySQL · django-cors-headers · Jazzmin admin

## Run it locally

```bash
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp online_store_api/.env.example online_store_api/.env   # fill in SECRET_KEY and MySQL details
python manage.py migrate
python manage.py runserver
```

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
