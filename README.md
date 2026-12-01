# 🎵 Explorador de Música

Aplicación web hecha con **Streamlit** para explorar, filtrar, editar y organizar una colección de canciones de Spotify a partir de un archivo CSV. Además de analizar los datos, incluye una sección de biblioteca donde se aplican estructuras de datos clásicas (listas, pilas, colas y listas enlazadas) a casos reales como playlists, historial y cola de reproducción.

## Características

- **Filtros en la barra lateral:** búsqueda por artista o canción, género, contenido explícito, y rangos de popularidad, danceability y energy.
- **Métricas dinámicas:** canciones filtradas, total de canciones y popularidad promedio.
- **Seis pestañas:**
  | Pestaña | Qué hace |
  |---|---|
  | 🏠 Inicio | Resumen general (géneros, artistas, álbumes), muestra de datos y estructura técnica del dataset. |
  | 📋 Datos | Tabla de canciones filtradas (primeras 1000), columnas adicionales opcionales y Top 10 por popularidad. |
  | ➕ Agregar canción | Formulario para añadir una canción nueva al dataset. |
  | ✏️ Consultar y modificar | Busca una canción por nombre y edita nombre, artista, género, popularidad, danceability y energy. |
  | 🎧 Biblioteca | Reproductor de Spotify, playlists, historial, cola de reproducción y lista enlazada. |
  | 📈 Estadísticas | Métricas, gráfico de popularidad por género, resumen estadístico y matriz de correlación. |
- **Guardado de cambios** en `spotify_modificado.csv` sin tocar el archivo original.
- **Portadas y reproductor** de Spotify mediante su API oEmbed y el reproductor incrustado.
- **Tema personalizado** (oscuro, con degradados y estilos CSS propios).

## Estructuras de datos implementadas

Todas están programadas desde cero en el código y se usan en la pestaña **🎧 Biblioteca**:

| Estructura | Clase | Principio | Uso en la app |
|---|---|---|---|
| Lista | `list` de Python | Orden de inserción | Playlists (diccionario nombre → lista de canciones). |
| Pila | `Pila` | LIFO | Historial de canciones reproducidas, con opción de deshacer. |
| Cola | `Cola` | FIFO | Cola de reproducción: se reproduce la primera que entró. |
| Lista enlazada | `ListaEnlazada` + `NodoLista` | Nodos con puntero al siguiente | Refleja el mismo orden de cada playlist, recorriendo nodo a nodo. |

## Requisitos

- Python 3.9 o superior
- Librerías:
  - `streamlit`
  - `pandas`
  - `matplotlib`
- Conexión a internet (solo para portadas y reproductor de Spotify; el resto funciona sin conexión).

## Instalación

```bash
# 1. (Opcional) Crear un entorno virtual
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate

# 2. Instalar dependencias
pip install streamlit pandas matplotlib
```

## Dataset

Coloca el archivo **`spotify.csv`** en la **misma carpeta** que el script. Está pensado para el dataset *Spotify Tracks Dataset* (Kaggle), con columnas como:

`track_id`, `artists`, `album_name`, `track_name`, `popularity`, `duration_ms`, `explicit`, `danceability`, `energy`, `key`, `loudness`, `mode`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `time_signature`, `track_genre`

Columnas **obligatorias** (la app muestra un error si falta alguna):
`track_id`, `track_name`, `artists`, `album_name`, `track_genre`, `popularity`, `explicit`, `danceability`, `energy`.

Para la pestaña de estadísticas también se usan `valence`, `tempo` y el resto de columnas numéricas.

### Limpieza automática al cargar

- Se elimina la columna `Unnamed: 0` si existe.
- Se descartan filas sin nombre de canción, artista o álbum.
- Se eliminan canciones duplicadas por `track_id`.

## Ejecución

Puedes iniciarla de dos formas (reemplaza `app.py` por el nombre de tu archivo):

```bash
# Opción A: ejecutar el script directamente
python app.py

# Opción B: con Streamlit
streamlit run app.py
```

Con la **opción A**, el script se relanza a sí mismo con Streamlit y aplica el tema oscuro configurado. La app se abre en `http://localhost:8501`.

## Estructura del proyecto

```
📁 proyecto/
├── app.py                    # Código de la aplicación
├── spotify.csv               # Dataset original (debes agregarlo)
└── spotify_modificado.csv    # Se genera al pulsar "Guardar cambios"
```

Si existe `spotify_modificado.csv`, la app lo carga automáticamente en lugar del original.

## Cómo usarla

1. **Filtra** desde la barra lateral; las métricas, la tabla y las estadísticas se actualizan al instante.
2. **Agrega o edita** canciones en sus pestañas respectivas.
3. Pulsa **💾 Guardar cambios** para guardar el dataset modificado en `spotify_modificado.csv`.
4. En **🎧 Biblioteca**, busca una canción, reprodúcela y pruébala con las estructuras: crea playlists, registra el historial, arma la cola o recorre la lista enlazada.

## Limitaciones conocidas

- Las **playlists, el historial y la cola** se guardan solo en la sesión (`st.session_state`); se pierden al recargar la página o cerrar la app.
- **💾 Guardar cambios** guarda únicamente el dataset de canciones, no las playlists.
- Las canciones agregadas manualmente reciben un `track_id` ficticio (`nuevo_<timestamp>`) y valores vacíos en las demás columnas, por lo que **no tendrán portada ni reproductor** de Spotify.
- La reproducción depende de Spotify y puede requerir iniciar sesión.
- Las tablas muestran como máximo 1000 filas, y las búsquedas de la biblioteca y de modificación, 30 y 50 resultados respectivamente.

## Tecnologías

- [Streamlit](https://streamlit.io/) – interfaz web
- [pandas](https://pandas.pydata.org/) – manejo de datos
- [Matplotlib](https://matplotlib.org/) – gráficos
- [Spotify oEmbed / Embed](https://developer.spotify.com/documentation/embeds) – portadas y reproductor
