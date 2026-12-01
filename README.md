# 🎓 Portal Web Institucional y Gestión Académica — IES N° 11

![Python](https://img.shields.io/badge/Python-3.12.8-blue?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1.3-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2F%20SQLite-336791?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Storage-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)

Portal web institucional desarrollado para el **Instituto de Educación Superior N° 11 (IES N° 11 - Jujuy)**. Combina una interfaz pública de consulta para estudiantes, aspirantes y visitantes con un panel interno para la gestión de contenidos asistida por IA y el seguimiento de datos estadísticos.

* **Sitio en producción:** [https://ies11-jujuy.onrender.com](https://ies11-jujuy.onrender.com)
* **Ubicación institucional:** Alvear 1145, San Salvador de Jujuy, Jujuy, Argentina

---

## Índice

1. [Descripción General](#descripción-general)
2. [Funcionalidades Principales](#funcionalidades-principales)
3. [Arquitectura y Stack Tecnológico](#arquitectura-y-stack-tecnológico)
4. [Estructura del Proyecto](#estructura-del-proyecto)
5. [Requisitos Previos](#requisitos-previos)
6. [Instalación y Ejecución en Local (Entorno Virtual)](#instalación-y-ejecución-en-local-entorno-virtual)
7. [Ejecución con Docker](#ejecución-con-docker)
8. [Variables de Entorno](#variables-de-entorno)
9. [Despliegue en Producción (Render + Supabase)](#despliegue-en-producción-render--supabase)
10. [Solución de Problemas Comunes](#solución-de-problemas-comunes)

---

## Descripción General

El portal centraliza la información académica e institucional del IES N° 11 en una única plataforma web:

* **Acceso público:** permite consultar la oferta de carreras, descargar planes de estudio y resoluciones en PDF, revisar horarios y calendario académico, leer novedades y utilizar un Asistente Virtual 24/7.
* **Acceso interno:** habilita módulos de gestión para el personal autorizado (con roles orientados a administración y análisis estadístico), incluyendo la carga manual o asistida por IA desde archivos PDF con validación humana previa antes de confirmar el registro.

---

## Funcionalidades Principales

### Navegación Pública (Estudiantes, Aspirantes y Visitantes)
* **Inicio:** slider principal de novedades, bloque sincronizado de *Próximas Fechas* (con acceso al calendario completo), tarjeta rápida a *Oferta Académica*, tarjetas de *Últimas Novedades Institucionales* y pie de página con contacto, redes oficiales y marco legal.
* **Institucional:** información general, identidad y datos de contacto del instituto.
* **Carreras:** catálogo de tecnicaturas superiores organizadas por área académica, con duración, número de resolución y acceso a los planes de estudio en PDF.
* **Horarios:** consulta de días, turnos y franjas horarias de cursada.
* **Calendario:** cronograma anual con fechas académicas, mesas de exámenes, inscripciones y eventos.
* **Asistente Virtual 24/7:** chatbot integrado para responder consultas frecuentes en lenguaje natural.
* **Tema visual:** selector entre modo claro y modo oscuro.

### Gestión, Roles y Estadísticas (Personal Autorizado)
* **Autenticación y roles:** acceso mediante *Ingresar* / *Salir*, habilitando las secciones de *Administración* y *Datos Estadísticos* según el perfil (`Administrador` o `Analista`).
* **Administración de Carreras:**
  * *Carga manual:* alta directa con nombre, área académica, duración, resolución y PDF opcional.
  * *Carga asistida por IA:* subida del PDF del plan de estudios/resolución, extracción automática de campos y vista previa con **validación humana obligatoria** antes del guardado definitivo.
  * *Catálogo activo:* revisión, edición y baja de carreras registradas.
* **Módulos de gestión institucional:** *Calendario Académico*, *Publicaciones de la Página*, *Slider de Portada* y *Administración de Alumnos*.
* **Datos Estadísticos:** visualización de métricas e indicadores del portal y su oferta académica.

---

## Arquitectura y Stack Tecnológico

* **Backend:** Python `3.12.8` y Django `5.1.3`
* **Frontend:** HTML5, CSS3, JavaScript y estilos con enfoque responsive / Tailwind CSS
* **Base de datos:** SQLite en desarrollo local y PostgreSQL en Supabase en producción
* **Almacenamiento de archivos:** Supabase Storage (bucket `carreras_pdf` para planes de estudio y resoluciones en PDF)
* **Inteligencia Artificial:** integración con API de IA para asistencia conversacional y extracción estructurada desde PDFs
* **Despliegue y contenedores:** Render, Docker y Docker Compose

---

## Estructura del Proyecto

La estructura general del repositorio sigue la organización estándar de un proyecto Django junto con los archivos de entorno y contenedores:

```text
Pagina-IES11/
├── manage.py              # Punto de entrada de comandos de Django
├── requirements.txt       # Dependencias de Python
├── Dockerfile             # Definición de imagen para contenedores
├── docker-compose.yml     # Orquestación local con Docker (si aplica)
├── .python-version        # Versión de Python fijada para despliegue (3.12.8)
├── .gitignore             # Archivos y carpetas excluidos de Git (.env, db.sqlite3, etc.)
└── ...                    # Aplicaciones Django, plantillas, archivos estáticos y configuración