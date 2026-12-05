# Denofa · Analizador de credibilidad de noticias

Aplicación web que ayuda a evaluar si una noticia es confiable. El usuario pega un **texto**, un **enlace** o sube una **captura de pantalla**, y Denofa devuelve un puntaje de credibilidad de 0 a 100, un veredicto, una explicación y los fragmentos sospechosos.

Funciona de forma **anónima**: sin registro ni cuentas. El historial se guarda solo para la sesión del navegador.

## Funcionalidades

- Tres formas de entrada: texto, URL de un artículo (se extrae el contenido de la página) e imagen (se lee el texto de la captura).
- Análisis con el modelo **Gemini** de Google y, sin clave configurada, un modo de demostración con reglas propias.
- Resultado con puntaje, veredicto, justificación y fragmentos marcados.
- Historial por sesión con vista de detalle y opción de borrarlo.
- Animaciones de carga para cada tipo de análisis e interfaz adaptable a móvil.
- Páginas de información: acerca de, privacidad, términos y contacto.

## Tecnologías

| Área | Herramientas |
|---|---|
| Backend | Python · Django 5 |
| Inteligencia artificial | API de Google Gemini (`google-genai`) |
| Extracción de contenido | Requests · BeautifulSoup |
| Base de datos | SQLite |
| Frontend | Plantillas de Django · CSS · JavaScript |

## Arquitectura hexagonal

```text
denofa/
├── domain/           reglas de negocio puras (validación y cálculo de credibilidad)
├── application/      casos de uso y puertos (interfaces)
└── infrastructure/   vistas de Django, modelos, plantillas y adaptadores
    └── adapters/     Gemini · extracción de URLs · repositorio del historial
```

La lógica de negocio no depende de Django ni de Gemini: cambiar el proveedor de IA o la base de datos solo requiere un adaptador nuevo.

## Ejecutar en local

Requisitos: Python 3.11 o superior.

```bash
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver       # http://127.0.0.1:8000
```

Para usar el análisis con Gemini, define la variable `GEMINI_API_KEY` antes de iniciar el servidor. Sin ella, la aplicación funciona en modo de demostración.

## Autor

**Marcos Chulde** · Estudiante de Ingeniería en Software, UNEMI · [github.com/marcosinten](https://github.com/marcosinten)
