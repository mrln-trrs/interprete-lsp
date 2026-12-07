---
id: rTcnqHwEFMs4qho9zedN
title: Validar la glosa antes de traducirla
excerpt: Por qué una predicción de la red no pasa directo al texto: umbral, estabilidad y plantillas.
status: draft
order: 1
tags: [decisión, calidad]
---

## Contexto

Una red de clasificación entrega una clase en cada ventana, aunque la mano solo esté de paso o la confianza sea baja. Si cada predicción llegara al texto, la salida sería ruidosa y daría la impresión de reconocer más de lo que reconoce.

## Decisión

Entre el motor de reconocimiento y el traductor hay un validador. Acepta una glosa solo si su confianza es de al menos 0,85 durante 10 cuadros consecutivos. Un cambio de clase, una caída de confianza o un hueco mayor de 200 ms reinician la cuenta. La traducción usa plantillas revisadas y no genera frases libres.

## Consecuencias

- La salida es más lenta, pero más estable.
- Los tres motores comparten el mismo validador y traductor.
- Las reglas son deterministas y se prueban en los límites (0,8499, 0,85 y 0,8501; 9, 10 y 11 cuadros).
- El vocabulario y las frases dependen de plantillas; ampliarlos requiere revisión lingüística.
- Los umbrales son valores iniciales y quedan por calibrar cuando exista un modelo real.
