---
title: Intento de cita
description: Descubra cómo las sugerencias de intentos de citas le ayudan a identificar brechas de biblioteca de mensajes al recomendar solicitudes de páginas que los sistemas de IA ya están citando.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%

---


# Intento de cita

Las sugerencias de intentos de citas le ayudan a identificar lagunas en su biblioteca de mensajes al recomendar peticiones de páginas a las que los sistemas de IA ya están accediendo como posibles fuentes de citas.

En lugar de decidir manualmente qué indicadores rastrear, Adobe Brand Visibility analiza la actividad de intentos de citas del tablero Tráfico agéntico para identificar páginas que ya son relevantes para los sistemas de IA. A continuación, genera sugerencias rápidas basadas en el contenido de esas páginas, lo que le ayuda a ampliar la cobertura rápida donde más importa.

## Cómo funcionan las sugerencias de intentos de citas {#how-it-works}

Adobe Brand Visibility genera sugerencias de intentos de cita mediante un flujo de trabajo de cuatro pasos.

### Identificación de páginas de alta señal {#identify-high-signal-pages}

Adobe Brand Visibility analiza la actividad de los intentos de citas para identificar las páginas a las que los sistemas de IA acceden de forma coherente como fuentes potenciales al generar respuestas.

En lugar de ver la actividad desde un solo punto en el tiempo, el análisis se centra en las páginas que muestran una actividad de cita coherente a lo largo del tiempo, lo que garantiza que las sugerencias se basen en una participación significativa de la IA.

### Analizar contenido de página {#analyze-page-content}

Para cada página correspondiente, Adobe Brand Visibility analiza el contenido de la página para comprender lo siguiente:

* De qué trata la página.
* El tipo de contenido, como un producto, un recurso, una asistencia técnica o una página de concentrador.
* La intención principal del usuario que la página está diseñada para responder.

Esta información ayuda a generar indicadores que reflejan con precisión el propósito y el contenido de la página.

### Comprobar la cobertura de mensajes existente {#check-existing-coverage}

Antes de generar nuevas sugerencias, Adobe Brand Visibility compara cada página con la biblioteca de mensajes existente.

Si la página ya está representada adecuadamente por uno o más indicadores configurados, no se generan nuevas sugerencias. Las páginas que no están suficientemente cubiertas se identifican como brechas de cobertura y se convierten en candidatos para nuevas sugerencias rápidas.

### Generar sugerencias de solicitud {#generate-prompt-suggestions}

Para cada hueco en la cobertura, Adobe Brand Visibility genera peticiones de datos basadas en el contenido de la página y en la audiencia a la que va dirigida.

Los mensajes generados son:

* Basado en el contenido de la página.
* Revisado por calidad y relevancia.
* Selecciónelo para eliminar mensajes duplicados o demasiado similares.
* Etiquetado con la categoría y tema o subcategoría adecuados.
* Acompañado de una explicación que describe por qué se recomendó el mensaje.

## Revisar sugerencias de intentos de citas {#review-suggestions}

Vaya a **Administración de mensajes** > **Estrategia de mensajes** y seleccione el filtro **Intento de cita**.

Las sugerencias se agrupan por brecha de cobertura e incluyen:

* Un resumen que explica por qué se generó la recomendación.
* La dirección URL de destino.
* Uno o más indicadores sugeridos.
* Metadatos complementarios, incluidos:
  * Categoría
  * Tema
  * Mercado
  * Intención
  * Indicador de marca
  * Razonamiento

El razonamiento ayuda a explicar por qué Adobe Brand Visibility seleccionó la dirección URL de destino para la generación de mensajes.

![Cola de estrategia de mensajes filtrada por intento de cita, que muestra una tarjeta de hueco de cobertura con la dirección URL de destino y la columna de razonamiento](/help/dashboards/assets/citation-attempt-suggestions.png)
