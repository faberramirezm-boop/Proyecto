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
