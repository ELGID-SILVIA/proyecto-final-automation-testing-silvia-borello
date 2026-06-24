# Automatización de Pruebas con Python
## Propósito del Proyecto

Este proyecto tiene como objetivo automatizar pruebas funcionales de una aplicación web utilizando herramientas de testing en Python.

Se busca validar el correcto funcionamiento de distintas funcionalidades mediante pruebas automatizadas, mejorando la calidad del software y reduciendo el esfuerzo manual.

---

## Tecnologías Utilizadas

- Python → Lenguaje principal de desarrollo  
- Pytest → Framework de testing  
- Selenium WebDriver → Automatización de navegadores  
- pytest-html → Generación de reportes en HTML  

---

## Estructura del Proyecto
project/
│.gitignore

 ├── logs/
 │   └── execution.log

 ├── pages/
 │   └── posts_api_page.py
 │   └── users_api_page.py

 ├── reports/
 │   └── report.html  # Reporteprincipal

 ├── tests/
 │   └── test_posts.py
 │   └── test_users.py

 ├── utils/
 │   └── logger.py

 ├── .gitignore
 ├── conftest.py   # Hook configurado
 ├── pytest.ini
 ├── README.md
 ├── requirements.txt

 ## Instalación de Dependencias
    pip install -r requirements.txt


## Ejecución de Pruebas

Ejecutar las pruebas con:
    pytest -v


## Generación de Reportes

Generar reporte HTML con:
    pytest proyecto-final/tests/test_posts.py -v --html=reporte.html

El archivo generado será:
    /reports/report.html

Abrirlo en un navegador para ver el detalle de ejecución.