# Gestlibros

Gestor CRUD de biblioteca personal construido con Django: alta, listado, edición y eliminación de libros.

![Demo](docs/Ejemplo01.gif)

## Características principales

- Listado de libros registrados
- Alta de nuevos libros (título, autor, fecha de publicación, género)
- Edición de libros existentes
- Eliminación de libros
- Validaciones de modelo: el título solo admite letras y espacios, el autor admite letras, espacios, puntos, guiones y apóstrofes, y la fecha de publicación no puede ser futura

## Stack tecnológico

- Python 3.13
- Django 5.2.5
- SQLite3
- HTML / CSS

## Instalación

Requiere Python 3.13 instalado y disponible en el PATH. Los comandos están pensados para PowerShell en Windows.

```powershell
git clone https://github.com/Hernandz09/Gestlibros_django.git
cd Gestlibros_django
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

La aplicación queda disponible en `http://127.0.0.1:8000/`.

> Si PowerShell bloquea la activación del entorno virtual con un error de política de ejecución, corré `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` antes de `Activate.ps1` y reintentá.

## Estructura del proyecto

```
Gestlibros_django/
├── gestion_libros/        # Configuración del proyecto Django
│   ├── settings.py        # Ajustes globales (apps, base de datos, estáticos)
│   ├── urls.py             # Enrutador raíz, incluye las URLs de la app libros
│   ├── wsgi.py / asgi.py   # Puntos de entrada para despliegue
├── libros/                 # App con la lógica de negocio
│   ├── models.py           # Modelo Libro y validadores personalizados
│   ├── views.py             # Vistas de listado, alta, edición y eliminación
│   ├── urls.py               # Rutas de la app (/, /nuevo/, /editar/<pk>/, /eliminar/<pk>/)
│   ├── admin.py               # Registro del modelo en el panel de administración
│   ├── migrations/             # Historial de migraciones de la base de datos
│   ├── static/style.css         # Hoja de estilos de la app
│   └── templates/libros/         # Plantillas HTML (lista, formulario, confirmación de borrado)
├── docs/Animation.gif      # Recurso visual para este README
├── manage.py                # Utilidad de línea de comandos de Django
└── requirements.txt          # Dependencias del proyecto
```

## Posibles mejoras futuras

- Agregar autenticación de usuarios para restringir el acceso al CRUD
- Cubrir `tests.py` con pruebas automatizadas de modelo y vistas
- Migrar a una base de datos productiva (PostgreSQL) para despliegue
- Agregar paginación y búsqueda en el listado de libros
- Externalizar `SECRET_KEY` y `DEBUG` a variables de entorno

## Autor

José Ignacio Hernández — [GitHub: Hernandz09](https://github.com/Hernandz09)
