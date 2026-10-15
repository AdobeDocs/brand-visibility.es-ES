---
title: Intento de cita
description: Descubra cómo Intento de cita le ayuda a identificar lagunas en la biblioteca de indicaciones al recomendar indicaciones para páginas que los sistemas de IA ya están citando.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 100%
---

# Intento de cita

Las sugerencias de Intento de cita le ayudan a identificar lagunas en su biblioteca de indicaciones al recomendar indicaciones de páginas a las que los sistemas de IA ya están accediendo como posibles fuentes de citas.

En lugar de decidir manualmente qué indicaciones rastrear, Adobe Brand Visibility analiza la actividad de intentos de citas del panel Tráfico agéntico para identificar páginas que ya son relevantes para los sistemas de IA. A continuación, genera sugerencias de indicaciones basadas en el contenido de esas páginas, lo que le ayuda a ampliar la cobertura de indicaciones donde más importa.

## Cómo funcionan las sugerencias de Intento de cita {#how-it-works}

Adobe Brand Visibility genera sugerencias de Intento de cita mediante un flujo de trabajo de cuatro pasos.

### Identificación de páginas de alta señal {#identify-high-signal-pages}

Adobe Brand Visibility analiza la actividad de los intentos de citas para identificar las páginas a las que los sistemas de IA acceden de forma coherente como fuentes potenciales al generar respuestas.

En lugar de ver la actividad desde un solo punto en el tiempo, el análisis se centra en las páginas que muestran una actividad de cita coherente a lo largo del tiempo, lo que garantiza que las sugerencias se basen en una participación significativa de la IA.

### Análisis del contenido de la página {#analyze-page-content}

Para cada página correspondiente, Adobe Brand Visibility analiza el contenido de la página para comprender lo siguiente:

* De qué trata la página.
* El tipo de contenido, como un producto, un recurso, asistencia técnica o una página central.
* La intención principal del usuario que la página está diseñada para responder.

Esta información ayuda a generar indicaciones que reflejan con precisión el propósito y el contenido de la página.

### Comprobación de la cobertura de indicaciones existente {#check-existing-coverage}

Antes de generar nuevas sugerencias, Adobe Brand Visibility compara cada página con la biblioteca de indicaciones existente.

Si la página ya está representada adecuadamente por una o más indicaciones configuradas, no se generan nuevas sugerencias. Las páginas que no están suficientemente cubiertas se identifican como lagunas de cobertura y se convierten en candidatas para nuevas sugerencias de indicaciones.

### Generación de sugerencias de indicaciones {#generate-prompt-suggestions}

Para cada laguna de cobertura, Adobe Brand Visibility genera indicaciones basadas en el contenido de la página y en la audiencia a la que va dirigida.

Las indicaciones generadas tienen las siguientes características:

* Se basan en el contenido de la página.
* Se revisa su calidad y relevancia.
* Se eliminan indicaciones duplicadas o demasiado similares.
* Se etiquetan con la categoría y el tema o la subcategoría adecuados.
* Se acompañan de una explicación que describe por qué se recomendó la indicación.

## Revisión de sugerencias de Intento de cita {#review-suggestions}

Vaya a **Administración de indicaciones** > **Estrategia de indicaciones** y seleccione el filtro **Intento de cita**.

Las sugerencias se agrupan por lagunas de cobertura e incluyen lo siguiente:

* Un resumen que explica por qué se generó la recomendación.
* La URL de destino.
* Una o más indicaciones sugeridas.
* Metadatos complementarios, entre los que se incluyen:
  * Categoría
  * Tema
  * Mercado
  * Intención
  * Indicador de marca
  * Razonamiento

El razonamiento ayuda a explicar por qué Adobe Brand Visibility seleccionó la URL de destino para la generación de indicaciones.

![Cola de Estrategia de indicaciones filtrada por Intento de cita, que muestra una tarjeta de laguna de cobertura con la URL de destino y la columna de razonamiento](/help/dashboards/assets/citation-attempt-suggestions.png)
