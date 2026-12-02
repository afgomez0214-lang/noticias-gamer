# 🎮 Redacción Gaming | Generador de Boletines en Vivo

Aplicación web en **Streamlit** conectada a la API de **Gemini (con Google Search Grounding)** y feeds **RSS** de medios especializados (Gematsu, VGC, Eurogamer, IGN) para generar boletines diarios o semanales de noticias de videojuegos listos para enviar.

## Características
- Redacción estructurada en 8 secciones fijas (asuntos, noticia bomba, ráfaga, lanzamientos, ofertas/juegos gratis, termómetro comunitario, hidden gem y cierre interactivo).
- Consulta web en tiempo real y panel de verificación de fuentes citadas.
- Selector de frecuencia (24h / 7 días), fecha, moneda local y zona horaria.
- Exportación directa en **Markdown (`.md`)** y **HTML maquetado para email (`.html`)**.
- Protección opcional con contraseña vía `st.secrets`.

## Ejecución local
1. Clona el repositorio y crea un entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # En Windows: .venv\Scripts\activate
   pip install -r requirements.txt
