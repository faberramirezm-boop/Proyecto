# 🎵 Explorador de Música — Reproductor Analítico con Estructuras de Datos

> Aplicación web interactiva desarrollada en **Python** con **Streamlit** que combina la **analítica de datos musicales** (sobre un catálogo de Spotify) con la implementación desde cero de **estructuras de datos lineales** (*listas, pilas, colas y listas enlazadas*) aplicadas a un reproductor funcional.

---

## 💡 1. Motivación e Idea del Proyecto

Al aprender **Estructuras de Datos**, los ejercicios suelen quedarse en ejemplos abstractos de consola (insertar números en una pila o imprimir nodos de texto). La idea detrás de este proyecto nació de una pregunta sencilla: **¿cómo funcionan realmente por debajo las aplicaciones que usamos todos los días, como Spotify?**

Cuando un usuario interactúa con una plataforma de streaming, cada acción responde a una estructura de datos clásica:
* Guardar canciones en una **Playlist** requiere una colección ordenada (**Lista**).
* El botón de **"Anterior" o historial reciente** necesita recuperar lo último que escuchaste (**Pila - LIFO**).
* La opción **"Añadir a la fila de reproducción"** exige respetar estrictamente el orden de llegada (**Cola - FIFO**).
* Recorrer una lista de reproducción canción tras canción hacia adelante funciona mediante referencias secuenciales (**Lista Enlazada**).

El objetivo fue construir una herramienta visual donde **no solo se analicen datos estadísticos de miles de canciones**, sino que el usuario pueda ver, tocar y comprobar en tiempo real cómo se comportan estas cuatro estructuras mientras escucha música.

---
## ⚙️ 2. ¿Cómo Funciona el Sistema? (Arquitectura Interna)

El archivo `Reproductor analitico.py` está diseñado en cinco capas lógicas que trabajan de forma coordinada:

### 2.1. Arranque Automático e Interfaz Personalizada
* **Autoejecución:** Mediante `streamlit.runtime.exists()`, el código detecta si fue lanzado con `python "Reproductor analitico.py"`. Si es así, ejecuta un subproceso que levanta el servidor de Streamlit automáticamente aplicando la paleta de colores oscuros sin que el usuario tenga que memorizar comandos de terminal.
* **Diseño CSS Inyectado:** Se sobrescriben los estilos nativos de Streamlit con degradados lineales, tarjetas translúcidas para métricas (`stMetric`) y pestañas personalizadas para lograr una estética similar a un reproductor moderno.

### 2.2. Pipeline de Carga y Limpieza de Datos (ETL)
1. **Prioridad de archivos:** Al iniciar, `cargar_datos()` busca primero `spotify_modificado.csv`. Si existe, carga los cambios guardados previamente por el usuario; si no, lee el dataset base `spotify.csv`.
2. **Validación y saneamiento:** Elimina columnas residuales de exportación (`Unnamed: 0`), verifica que existan las 9 columnas críticas, descarta registros sin nombre/artista/álbum (`dropna`) y elimina canciones duplicadas por `track_id` (`drop_duplicates`), reiniciando los índices del `DataFrame`.

### 2.3. Motor de Filtrado Reactivo y CRUD
* **Barra lateral en tiempo real:** Cada movimiento en los deslizadores (*Popularidad, Danceability, Energy*), selectores de género o caja de búsqueda filtra el `DataFrame` en memoria y recalcula instantáneamente los KPIs superiores y las gráficas.
* **Creación y Edición (CRUD):** Permite insertar canciones nuevas (asignándoles un identificador único `nuevo_<timestamp>`) o buscar registros existentes para modificar sus métricas y guardarlos permanentemente en disco.

### 2.4. Integración con Spotify (Sin API Key)
* Para evitar que el proyecto dependa de credenciales privadas o tokens que caducan, `obtener_informacion_spotify()` consulta el endpoint público **Spotify oEmbed** usando `urllib` para extraer la carátula del álbum (`thumbnail_url`), almacenando el resultado en caché por 24 horas (`@st.cache_data(ttl=86400)`).
* La reproducción de audio se resuelve incrustando el reproductor oficial de Spotify mediante un `iframe` dinámico construido con el `track_id` de la canción activa.

### 2.5. Implementación de Estructuras de Datos (Pestaña 🎧 Biblioteca)

| Estructura | Clase / Implementación | Principio | Funcionamiento dentro de la App |
| :--- | :--- | :--- | :--- |
| **Lista** | `list` nativa de Python | Orden de inserción | Gestiona las **Playlists** dentro de un diccionario (`{"Favoritos": [...]}`). Permite crear listas nuevas, validar duplicados antes de insertar (`append`) y eliminar el último elemento (`pop`). |
| **Pila** | Clase `Pila` | **LIFO** (*Último en entrar, primero en salir*) | Gestiona el **Historial**. Cada vez que se reproduce o registra una canción, se ejecuta `apilar()`. Al mostrarlo, invierte el orden para ver lo más reciente arriba y permite "Deshacer" mediante `desapilar()`. |
| **Cola** | Clase `Cola` | **FIFO** (*Primero en entrar, primero en salir*) | Gestiona la **Cola de reproducción**. Las canciones pendientes se añaden al final (`encolar()`). Al pulsar *"Reproducir siguiente"*, `desencolar()` extrae la primera canción en espera, la envía al reproductor y la apila en el historial. |
| **Lista Enlazada** | Clases `NodoLista` y `ListaEnlazada` | Nodos enlazados por punteros (`siguiente`) | Espeja el contenido de cada playlist en nodos independientes. Permite recorrer la secuencia desde `self.cabeza` hasta `None`, mostrando visualmente el encadenamiento (`Nodo 1 → Nodo 2...`). |

---
