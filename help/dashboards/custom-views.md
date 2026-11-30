---
title: Vistas personalizadas
description: Aprenda a utilizar las vistas personalizadas en Adobe Brand Visibility para crear paneles personalizados con las métricas, visualizaciones y filtros que importan a su marca.
source-git-commit: a5dc58108ea63070d65876a4e3499c673ac0e69a
workflow-type: tm+mt
source-wordcount: '1330'
ht-degree: 6%
---

# Vistas personalizadas {#custom-views}

Las vistas personalizadas en Adobe Brand Visibility le permiten crear paneles personalizados que reúnen las métricas y visualizaciones relevantes para su marca. Puede utilizar vistas preconfiguradas como punto de partida o crear sus propias vistas seleccionando métricas, tipos de visualización, dimensiones y filtros.

Utilice las vistas personalizadas para:

* Cree paneles adaptados a sus necesidades de informes y análisis.
* Reunir métricas de diferentes áreas de Adobe Brand Visibility en una sola vista.
* Personalice cómo se visualizan los datos de rendimiento.
* Aplique filtros para enfocar el análisis.
* Anote eventos significativos, como lanzamientos de campañas o cambios de productos, en gráficos de series temporales.
* Guarde las vistas usadas con frecuencia como favoritas.
* Importar y exportar vistas.

## Cómo acceder a las vistas personalizadas {#access}

1. Inicie sesión en Adobe Brand Visibility.
1. Vaya a **Vistas personalizadas**.
1. Seleccione la marca y el sitio que desee analizar.

La página Vistas personalizadas proporciona acceso a las vistas preconfiguradas y a las vistas que cree.

![Página de vistas personalizadas que muestra las fichas Todos y Favoritos, el campo Buscar vistas y la lista de vistas preconfiguradas](/help/dashboards/assets/custom-views-list.png)

### Examinar vistas disponibles {#browse}

Utilice las siguientes pestañas para examinar las vistas:

* **Todo:** Muestra todas las vistas disponibles.
* **Favoritos:** muestra las vistas que ha marcado como favoritas.

Use **Buscar vistas** para encontrar una vista específica.

La lista de vistas muestra la siguiente información:

| Columna | Descripción |
|---|---|
| Nombre | Nombre y descripción de la vista. |
| Creado por | El usuario o sistema que creó la vista. |
| Modificado por | El usuario que modificó la vista por última vez. |
| Visibilidad | La configuración de visibilidad asociada con la vista. |
| Última actualización | La fecha y la hora de la última actualización de la vista. |

## Vistas preconfiguradas {#preconfigured-views}

Adobe Brand Visibility proporciona un conjunto de vistas preconfiguradas para ayudarle a empezar sin crear un tablero desde cero.

| Ver | Descripción |
|---|---|
| Información general | Proporciona una vista consolidada de la visibilidad de la marca, el tráfico real, los tráficos de referencia, la opinión y el rendimiento competitivo. |
| Presencia de marca | Explore dónde, con qué frecuencia y en qué temas se menciona su marca en las respuestas generadas por IA. |
| Tráfico agéntico | Monitorice las interacciones del agente de IA y los patrones de tráfico automatizados. |
| Tráfico de referencia | Analizar fuentes de tráficos de referencia, patrones de referencia y métricas de conversión. |
| Oportunidades | Revisar las oportunidades existentes, los problemas identificados y las cifras de tráfico proyectadas. |
| Análisis de opinión | Analice los porcentajes de opinión, mencione la distribución, las tendencias y las comparaciones de marca. |
| Rendimiento de competidores | Compare cuota de voz, visibilidad, posición y menciones entre marcas. |

Seleccione una vista preconfigurada para explorar sus métricas y visualizaciones. También puede duplicar una vista preconfigurada y personalizar la copia para adaptarla a sus necesidades de creación de informes.

## Creación de una vista personalizada {#create-view}

Puede crear una vista personalizada desde cero y agregar widgets para crear el panel.

Para crear una vista personalizada:

1. Vaya a **Vistas personalizadas**.
1. Seleccione **Crear vista**.
1. Introduzca un nombre para la vista.
1. Introduzca una descripción.
1. Seleccione **Crear**.

![Crear cuadro de diálogo de vista con campos Nombre y Descripción](/help/dashboards/assets/custom-views-create-view.png)

La vista recién creada se abrirá con un panel vacío. Seleccione **Agregar widget** para agregar su primera visualización.

![Vaciar vista personalizada con los botones Exportar, Editar vista, Anotaciones y Agregar widget](/help/dashboards/assets/custom-views-empty-view.png)

## Adición y configuración de widgets {#widgets}

Los widgets son los componentes individuales de una vista personalizada. Cada widget muestra datos en función de las métricas, el tipo de visualización, las dimensiones de agrupación y los filtros seleccionados.

Para agregar un widget:

1. Abra una vista personalizada.
1. Seleccione **Agregar widget**.
1. Escriba un título de widget.
1. Seleccione las métricas que desee visualizar.
1. Seleccione un tipo de visualización.
1. Configure opciones de visualización, dimensiones de agrupación y filtros adicionales, si están disponibles.
1. Revise la vista previa.
1. Seleccione **Guardar widget**.

![Cree un nuevo cuadro de diálogo de widget con el selector de métricas abierto](/help/dashboards/assets/custom-views-widget-metric-selector.png)

### Seleccionar métricas {#select-metrics}

Utilice el selector **Métrica** para examinar y seleccionar las métricas que desee incluir en un widget. Las métricas están organizadas por categoría. Use **Métrica de búsqueda** para encontrar una métrica específica.

Por ejemplo, las métricas de Presencia de marca incluyen:

* Cuota de voz
* Visibilidad de la marca
* Visibilidad de fuente
* Indicaciones que mencionan la marca
* Indicaciones que citan la marca
* Total de indicaciones

### Seleccionar un tipo de visualización {#select-visualization}

Utilice el selector **Visualización** para elegir cómo se muestran las métricas seleccionadas. Los tipos de visualización disponibles incluyen:

| Visualización | Descripción |
|---|---|
| KPI | Mostrar valores de métricas clave. |
| Línea | Visualice los cambios en las métricas a lo largo del tiempo. |
| Barra vertical | Comparar valores utilizando barras verticales. |
| Barra horizontal | Comparar valores utilizando barras horizontales. |
| Anillo | Visualice la distribución de los valores. |
| Tabla | Mostrar datos en formato tabular. |

Según la visualización seleccionada, pueden estar disponibles opciones de configuración adicionales:

* **Tema de color:** Personalice los colores utilizados en la visualización.
* **Serie de pila:** muestra la serie de datos como barras apiladas en visualizaciones compatibles.

### Agrupar datos {#group-data}

Utilice el selector **Agrupar por** para desglosar las métricas seleccionadas por las dimensiones disponibles. Las dimensiones de agrupación disponibles dependen de la métrica seleccionada.

Por ejemplo, al visualizar la Cuota de voz, puede agrupar los datos por competidor para comparar la cuota de voz entre marcas de la competencia.

### Aplicar filtros de widget {#widget-filters}

Seleccione **Agregar filtro** dentro del generador de widgets para restringir los datos mostrados en el widget.

Los filtros disponibles dependen de las métricas seleccionadas y de la configuración del widget.

## Filtrado de una vista personalizada {#filter-view}

Utilice los filtros de la parte superior de una vista personalizada para restringir el análisis.

| Filter | Descripción |
|---|---|
| Marca | Seleccione la marca que desee analizar. |
| Sitio | Seleccione el sitio web que desee analizar. |
| Plataforma | Seleccione la plataforma de IA. |
| Intervalo de fecha | Seleccione el periodo del informe. |

Seleccione **Agregar filtro** para aplicar filtros adicionales admitidos por los widgets de la vista.

>[!NOTE]
>
>La disponibilidad de filtros adicionales depende de los widgets activos incluidos en la vista. Si ninguno de los widgets actuales admite filtros adicionales, la opción Añadir filtro no está disponible.

## Añadir anotaciones {#annotations}

Las anotaciones le permiten marcar fechas significativas en los gráficos de series temporales en una vista personalizada. Por ejemplo, puede agregar anotaciones para lanzamientos de campañas o cambios de productos para revisar las tendencias de rendimiento junto con estos eventos.

Para añadir una anotación:

1. Abra una vista personalizada.
1. Seleccionar **anotaciones**.
1. Seleccione la fecha del evento.
1. Introduzca una etiqueta.
1. Si lo desea, introduzca una descripción.
1. En **Se aplica a**, seleccione una de las siguientes opciones:
   * **Todas las marcas:** Aplicar la anotación a todas las marcas.
   * **Marcas específicas:** Aplicar la anotación a marcas seleccionadas.
1. Seleccione **Añadir**.
1. Seleccione **Listo**.

Las anotaciones proporcionan un contexto adicional al interpretar los cambios en los gráficos de series temporales.

## Administrar vistas personalizadas {#manage}

En la lista Vistas personalizadas, seleccione los puntos suspensivos (...) junto a una vista para acceder a sus acciones disponibles.

| Acción | Descripción |
|---|---|
| Ver | Abra la vista para explorar sus métricas y visualizaciones. |
| Editar | Modifique la vista. |
| Duplicado | Cree una copia de la vista. |
| Exportar | Exporte la vista. |
| Eliminar | Elimine la vista donde sea compatible. |

>[!NOTE]
>
>Las acciones disponibles pueden variar según la vista. Las vistas creadas por el sistema no se pueden eliminar.

### Edición de una vista personalizada {#edit}

Abra una vista personalizada y seleccione **Editar vista** para modificar la vista. También puede acceder a la acción Editar desde la lista Vistas personalizadas.

### Duplicación de una vista {#duplicate}

Para crear una copia de una vista existente:

1. Vaya a **Vistas personalizadas**.
1. Busque la vista que desee duplicar.
1. Seleccione los puntos suspensivos (...) junto a la vista.
1. Seleccione **Duplicado**.

Utilice la vista duplicada como punto de partida para su propio panel.

### Agregar una vista a favoritos {#favorites}

Seleccione el icono de estrella junto a una vista para marcarla como favorita. Puede marcar una vista como favorita desde la lista Vistas personalizadas o desde la vista.

Para acceder a tus vistas favoritas, ve a la pestaña **Favoritos**. Vuelva a seleccionar el icono de estrella para eliminar una vista de sus favoritos.

## Importación y exportación de vistas {#import-export}

Vistas personalizadas admite la importación y exportación de vistas.Para importar una vista, vaya a **Vistas personalizadas** y seleccione **Importar**.

Para exportar una vista, utilice cualquiera de las siguientes opciones:

* Seleccione los puntos suspensivos (...) junto a una vista en la lista Vistas personalizadas y seleccione **Exportar**.
* Abra una vista y seleccione **Exportar**.

## Vistas personalizadas en acción {#in-action}

### Comparación de la cuota de voz entre competidores {#compare-share-of-voice}

Cree un widget para comparar la cuota de voz de distintas marcas de la competencia.

Configure el widget de la siguiente manera:

| Configuración | Selección |
|---|---|
| Título del widget | Cuota de voz por competidor |
| Métrica | Cuota de voz |
| Visualización | Barra vertical |
| Agrupar por | Competidor |

Revise la visualización en la sección Vista previa y seleccione **Guardar widget** para agregarlo a la vista personalizada.

![Crear un nuevo cuadro de diálogo de widget configurado para mostrar la Cuota de voz por competidor como un gráfico de barras verticales](/help/dashboards/assets/custom-views-widget-share-of-voice.png)

![Vista personalizada que muestra la Cuota de voz del widget de la competencia](/help/dashboards/assets/custom-views-share-of-voice-widget-added.png)
