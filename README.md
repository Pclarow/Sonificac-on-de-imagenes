# Sonificación de Datos e Imágenes

**Entrega N°4 · Unidad 1: Interfaces Sonoras**  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro

▶️ **Ver proyecto:** https://pclarow.github.io/Sonificac-on-de-imagenes/  
🎬 **Video demostrativo:** https://pclarow.github.io/videos-proyectos/videos-livianos/sonificacion.mp4  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

## Descripción

Dos experimentos de **traducción sensorial**: convertir datos y una imagen en sonido, para que se puedan **escuchar** y no solo mirar.

1. **Sistema Solar:** cada planeta toca una nota hecha a partir de sus datos reales.
2. **Astronauta DJ:** una imagen que se "toca" como un theremín: al pasar el cursor, cada píxel suena según su color y su posición.

- **Experiencia abordada:** entender datos e imágenes con el oído.
- **Público / contexto:** educación y divulgación científica; también como idea de accesibilidad para personas con baja visión.

## Objetivos

- Definir un mapeo claro entre cada variable de dato y un parámetro sonoro.
- Sintetizar el sonido en tiempo real en el navegador, sin archivos de audio.
- Explicar el mapeo con tablas para que el usuario entienda lo que escucha.

## Mapeo del Sistema Solar

| Dato | Parámetro sonoro | Por qué |
|---|---|---|
| Distancia al Sol (UA) | Tono | Escala logarítmica: más lejos, más grave |
| Diámetro (km) | Forma de onda (timbre) | Planetas chicos: senoidal; gigantes gaseosos: diente de sierra |
| Temperatura (°C) | Corte del filtro (brillo) | Más calor, sonido más brillante |
| Período orbital (días) | Duración de la nota | Órbitas largas, notas largas |

## Mapeo de la imagen

| Variable de la imagen | Parámetro sonoro | Por qué |
|---|---|---|
| Brillo del píxel | Frecuencia (tono) | Zonas claras suenan agudas; sombras, graves |
| Posición horizontal (X) | Paneo estéreo | El sonido viaja de izquierda a derecha con el cursor |
| Posición vertical (Y) | Volumen | Arriba suena más fuerte; abajo, más suave |
| Saturación del color | Corte del filtro (timbre) | Colores intensos dan un timbre más rico |

## Tecnologías

- **Web Audio API**: osciladores, filtros, ganancia y paneo estéreo.
- Canvas 2D para leer el color de cada píxel.
- HTML, CSS y JavaScript; GitHub Pages.

## Cómo usarlo

1. Abrir https://pclarow.github.io/Sonificac-on-de-imagenes/ con sonido.
2. **Módulo 01:** hacer clic en un planeta o en **Reproducir secuencia**.
3. **Módulo 02:** pasar el cursor sobre la imagen, o usar **Escanear imagen** para recorrerla de izquierda a derecha.

No necesita instalación. En local basta con abrir `index.html`.

## Cómo funciona

```mermaid
flowchart LR
  subgraph Datos
    P["Planeta"] --> M1["Tabla de mapeo"]
  end
  subgraph Imagen
    C["Cursor sobre píxel"] --> RGB["Color y posición"]
  end
  M1 --> W["Web Audio: oscilador → filtro → ganancia → paneo"]
  RGB --> W
  W --> S["Salida de audio"]
```

## Proceso

1. **Elección de datos:** datos públicos de los 8 planetas (distancia, diámetro, temperatura y período).
2. **Diseño del mapeo:** una variable para cada parámetro sonoro, explicado en tablas.
3. **Prototipo de datos:** cada planeta dispara su nota; luego se sumó la secuencia completa.
4. **Iteración con imagen:** se pasó de datos a una imagen explorable con el cursor y un escaneo automático.

Historial de cambios: https://github.com/Pclarow/Sonificac-on-de-imagenes/commits/main

## Archivos

```
Sonificac-on-de-imagenes/
├── README.md
└── index.html   los dos módulos (HTML, CSS y JS, imagen incluida)
```
