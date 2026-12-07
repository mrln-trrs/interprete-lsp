---
id: cUZkuZByuckkh5zqHqBF
title: Intérprete de Lengua de Señas Peruana (LSP) con IA
excerpt: Prototipo académico que convierte señas de la cámara en glosas y en español: detección de manos, red LSTM/GRU, reglas de estabilidad y plantillas. Aún no tiene un modelo entrenado con señas reales.
status: published
name: Intérprete LSP
summary: Prototipo de interpretación de Lengua de Señas Peruana desde una cámara común, con vocabulario cerrado y sin modelo entrenado todavía.
projectStatus: active
stack: [Python 3.11, MediaPipe, TensorFlow/Keras, Flask, Prolog, Arduino]
repoUrl: https://github.com/mrln-trrs/interprete-lsp
startedAt: 2026-09-08
sections: [architecture, decisions]
---

Muchas personas oyentes no conocen la Lengua de Señas Peruana. **Intérprete LSP** es un prototipo académico que toma el video de una cámara común, extrae los puntos de las manos con MediaPipe y propone una glosa por cada seña. Las glosas aceptadas se arman como una oración en español, que se muestra en pantalla y, si el usuario lo activa, se lee en voz alta.

El código de captura, entrenamiento, inferencia y la API funciona de punta a punta. **Todavía no existe un modelo entrenado con señas reales**: falta el corpus. El entrenamiento con el corpus abierto PeruSIL está planificado en otra PC mediante Docker (`scripts/entrenar_perusil.sh`). Mientras tanto, la demo usa un banco de prototipos y una regla geométrica para el saludo «Hola».

- **Visión:** 21 puntos por mano, 126 valores por cuadro, normalizados respecto a la muñeca.
- **Modelo:** ventana de un segundo remuestreada a 30 instantes y red LSTM/GRU, sin modelo entrenado aún.
- **Supervisión:** una glosa solo se acepta con confianza de al menos 0,85 durante 10 cuadros seguidos.
- **Salida:** texto, voz local opcional y Arduino opcional.
- **Calidad:** suite de pruebas automáticas; la auditoría del repo mantiene el dictamen «no apto para release».

Proyecto del curso de Inteligencia Artificial (UPSJB, 2026). El código es público en el repositorio de GitHub.
