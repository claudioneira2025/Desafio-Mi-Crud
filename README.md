# Desafío Mi CRUD

Aplicación web sencilla hecha con **Django** que implementa un CRUD (Crear, Leer, Actualizar, Eliminar) sobre un modelo de datos.

## Funcionalidades

- Listar registros (`Dato`) y productos (`Producto`).
- Crear un nuevo registro.
- Editar un registro existente.
- Eliminar un registro con confirmación.

## Tecnologías

- Python
- Django 5.2
- Base de datos compatible con MySQL/TiDB (`mysqlclient`, `django-tidb`)

## Estructura del proyecto

```text
mi_crud/
├── config/          # Configuración del proyecto Django
├── miapp/           # Aplicación principal (modelos, vistas, urls, templates)
├── manage.py
├── requirements.txt
└── datos.json
```

## Requisitos

- Python 3.10+ (recomendado)
- pip
- Un servidor MySQL/TiDB (o ajustar la configuración de base de datos en `config/settings.py`)

## Instalación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/claudioneira2025/Desafio-Mi-Crud.git
   cd Desafio-Mi-Crud
   ```

2. Crear y activar un entorno virtual:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux/macOS
   source venv/bin/activate
   ```

3. Instalar dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Configurar la base de datos en `config/settings.py` según tu entorno.

5. Aplicar migraciones:

   ```bash
   python manage.py migrate
   ```

6. Ejecutar el servidor de desarrollo:

   ```bash
   python manage.py runserver
   ```

7. Abrir en el navegador:

   - App: http://127.0.0.1:8000/
   - Admin: http://127.0.0.1:8000/admin/

## Rutas principales

| Ruta | Descripción |
|------|-------------|
| `/` | Lista de registros y productos |
| `/crear/` | Crear un nuevo registro |
| `/editar/<id>/` | Editar un registro |
| `/eliminar/<id>/` | Eliminar un registro |
| `/admin/` | Panel de administración de Django |

## Autor

Proyecto desarrollado como desafío de práctica (CRUD con Django).
