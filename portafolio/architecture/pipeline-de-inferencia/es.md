---
id: eYjvUmGHlHpjKFLhyjfu
title: Del video a la oración en español
excerpt: Cómo viaja un cuadro de cámara hasta convertirse en texto: detección, normalización, ventana temporal, motor de reconocimiento, validador y traductor.
status: draft
order: 1
tags: [arquitectura, visión, python]
---

## Visión general

El navegador envía unos 12 cuadros por segundo al servidor Flask (`POST /api/v1/process-frame`). El servidor valida la sesión y la imagen, detecta las manos y entrega el resultado a un motor de reconocimiento. Después, un validador decide si la glosa propuesta es estable y un traductor la convierte en español.

```mermaid
flowchart LR
    A[Navegador<br/>cuadros JPEG] --> B[API de sesiones<br/>valida JSON e imagen]
    B --> C[MediaPipe Hands<br/>21 puntos por mano]
    C -->|126 valores| D{Motor de la sesión}
    D --> E[Red LSTM/GRU]
    D --> F[Banco de prototipos]
    D --> G[Regla del saludo]
    E & F & G -->|glosa y confianza| H[Validador<br/>0,85 y 10 cuadros]
    H --> I[Traductor<br/>plantillas en español]
    I --> J[Texto en pantalla<br/>voz local opcional]
    H --> K[Arduino opcional]
```

## Representación de la seña

- **Detección:** MediaPipe Hands entrega 21 puntos (x, y, z) por mano, hasta dos manos.
- **Vector por cuadro:** 126 valores, 63 por mano. Si una mano no aparece, sus 63 valores son cero.
- **Normalización:** por mano se resta la muñeca y se divide por la distancia entre la muñeca y el nudillo medio. Así la posición y la distancia a la cámara no cambian el resultado.
- **Ventana temporal:** se toma un segundo de cuadros y se remuestrea a 30 instantes fijos. Si entre dos cuadros pasan más de 200 ms, la ventana se descarta. El resultado es una matriz de 30 × 126.

El formato está versionado en el código (`hands-126-v1` y `wrist-palm-v1`). El modelo guarda esas versiones y el servidor rechaza un modelo que no coincida. Cambiar la normalización obliga a capturar y entrenar de nuevo.

## Tres motores, un mismo contrato

| Motor | Se activa con | Qué reconoce | ¿Se entrena? |
|---|---|---|---|
| Red LSTM/GRU | `--model-dir` | Vocabulario cerrado de 9 clases | Sí, pero aún no hay modelo con señas reales |
| Banco de prototipos | `--media-demo` | Números, abecedario y meses | No |
| Regla del saludo | `--gesture-demo` | «Hola» con la mano abierta agitada | No |

Los tres devuelven una glosa y una confianza, de modo que comparten validador, traductor e interfaz. El servidor admite un motor a la vez. Sin `--model-dir`, la interfaz informa que no hay modelo y solo muestra la detección de manos.

## Validación y traducción

El validador acepta una glosa si su confianza es de al menos 0,85 durante 10 cuadros consecutivos. Un cambio de clase, una caída de confianza o un hueco mayor de 200 ms reinician la cuenta. La regla está en Python (`src/logic/validator.py`) y existe una versión en Prolog (`src/logic/lsp_rules.pl`) como prueba de concepto.

El traductor usa plantillas revisadas: `[YO, QUERER, AGUA]` se muestra como «Yo quiero agua.». Si la secuencia no tiene plantilla, se muestran las glosas con el aviso «Sin plantilla disponible», sin completar frases libres.

## Entrenamiento previsto

Con el corpus abierto PeruSIL (PUCP, CC0), el script `scripts/entrenar_perusil.sh` descarga los datos, importa los puntos de las manos, valida el corpus y entrena y evalúa el modelo. El plan elige 12 glosas con 655 clips. No se ha ejecutado un entrenamiento real y el repositorio no publica métricas de reconocimiento.
