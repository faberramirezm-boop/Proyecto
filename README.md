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

## 🚧 3. Dificultades Presentadas y Soluciones Técnicas

Durante el desarrollo del proyecto surgieron varios retos técnicos propios de trabajar con interfaces web reactivas y grandes volúmenes de datos:

1. **La naturaleza *stateless* (sin memoria) de Streamlit:**
   * *Problema:* En Streamlit, cada clic en un botón vuelve a ejecutar todo el script de arriba abajo, lo que borraba las playlists, vaciaba la pila del historial y reiniciaba los cambios hechos al CSV.
   * *Solución:* Se encapsuló tanto el `DataFrame` como las instancias de `Pila`, `Cola`, `ListaEnlazada` y el diccionario de playlists dentro de `st.session_state`, garantizando persistencia durante toda la sesión del usuario.

2. **Sincronización entre Playlists (Listas) y Listas Enlazadas:**
   * *Problema:* Al crear nuevas playlists dinámicamente o eliminar la última canción, la lista nativa de Python y la `ListaEnlazada` podían quedar desincronizadas.
   * *Solución:* Se implementó un bloque de verificación en cada ciclo de ejecución que crea automáticamente una instancia `ListaEnlazada` para cualquier playlist nueva y ejecuta en paralelo las operaciones de inserción (`append` / `agregar`) y borrado (`pop` / `quitar_ultimo`).

3. **Colisión de nombres y rendimiento con miles de registros:**
   * *Problema:* Datasets de Spotify contienen decenas de miles de canciones y múltiples versiones con el mismo nombre y artista, lo que confundía a los menús desplegables (`selectbox`) y ralentizaba el navegador.
   * *Solución:* Se limitaron las vistas tabulares a 1,000 filas y los selectores de búsqueda a 30–50 coincidencias. Además, si dos canciones comparten nombre y artista en la biblioteca, el sistema concatena automáticamente su `track_id` entre paréntesis para desambiguarlas.

4. **Bloqueos y tiempos de espera al consultar carátulas de Spotify:**
   * *Problema:* Consultar Spotify en cada recarga de pantalla hacía lenta la interfaz, y las canciones agregadas manualmente (`nuevo_...`) generaban errores al no existir en Spotify.
   * *Solución:* Se implementó caché de 24 horas (`@st.cache_data`), manejo controlado de excepciones de red (`URLError`, `TimeoutError`) y un respaldo visual informativo cuando una canción no posee portada disponible.

5. **Compatibilidad entre versiones de Streamlit:**
   * *Problema:* Parámetros modernos de ancho en tablas y botones (`width="stretch"`) arrojaban `TypeError` en entornos con versiones anteriores de la librería.
   * *Solución:* Se envolvieron estos componentes en bloques `try / except TypeError` que recurren automáticamente al parámetro clásico `use_container_width=True`.

---
## 🖥️ 4. Estructura de Pestañas para la Demostración

1. **🏠 Inicio:** Resumen ejecutivo del catálogo (total de géneros, artistas y álbumes), muestra de 10 canciones y auditoría técnica de columnas y valores nulos.
2. **📋 Datos:** Tabla dinámica conectada a los filtros laterales, selector de columnas extra (*valence, tempo, acousticness, etc.*) y tabla **Top 10 por popularidad**.
3. **➕ Agregar canción:** Formulario con validaciones de campos obligatorios para insertar nuevos registros al catálogo.
4. **✏️ Consultar y modificar:** Buscador instantáneo que carga la ficha de cualquier canción y permite editar sus atributos numéricos y de texto.
5. **🎧 Biblioteca:** Módulo central de estructuras de datos con reproductor Spotify embebido, gestión de Playlists, Pila de historial, Cola de reproducción y recorrido por Nodos.
6. **📈 Estadísticas:** KPIs filtrados, gráfico de barras horizontales con Matplotlib (Top 10 géneros más populares), resumen estadístico y matriz de correlación.

---
## 🚀 5. Instalación y Ejecución

```bash
# 1. Instalar las librerías necesarias
pip install streamlit pandas matplotlib

# 2. Verificar que 'spotify.csv' esté en la misma carpeta que el script:
# 📁 carpeta_proyecto/
# ├── Reproductor analitico.py
# └── spotify.csv

# 3. Ejecutar el programa (abre automáticamente http://localhost:8501)
python "Reproductor analitico.py"
