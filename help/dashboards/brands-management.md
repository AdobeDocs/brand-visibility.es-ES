---
title: Administración de marcas
description: Aprenda a utilizar la administración de marcas para crear marcas, configurar mercados, administrar direcciones URL y conexiones y organizar mensajes.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# Administración de marcas

La administración de marcas es el lugar central para configurar y administrar las marcas que supervisa en Adobe Brand Visibility. Desde aquí, puede crear marcas, configurar los mercados donde se supervisa su marca, administrar sitios web y alias, organizar indicadores y rastrear otras marcas en su mercado.

Cada Presencia de marca, estrategia de mensajes, biblioteca de mensajes y oportunidad de Adobe Brand Visibility está asociada a una marca.

![La página de administración de marcas enumera las marcas activas y pendientes](/help/dashboards/assets/brands-management-overview.png)

## Crear una marca {#create-a-brand}

Una marca representa el negocio, el producto o la organización que desea supervisar en las respuestas generadas por IA.

Durante la experiencia de prueba, debe crear una sola marca como parte de la incorporación. Las ediciones mejoradas admiten la creación y administración de varias marcas desde la administración de marcas.

Para crear una marca:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione **Crear marca**.
1. Introduzca el nombre de la marca.
1. Opcionalmente, proporcione una descripción.
1. Seleccione el sector.
1. Asociar la marca a un sitio web.
1. Seleccione **Crear**.

También puede guardar una marca como **Pendiente** antes de activarla si requiere una revisión adicional.

![Agregue un asistente de marca que muestre el paso Conceptos básicos con nombre de marca, descripción y sector](/help/dashboards/assets/brands-management-create-brand.png)

## Configuración de mercados {#configure-markets}

Los mercados definen dónde Adobe Brand Visibility mide su Presencia de marca.

Cada mercado incluye:

* País o región
* Idioma
* Sitio web

Puede configurar varios mercados para cada marca para monitorizar cómo aparece su marca en diferentes regiones e idiomas.

Las ediciones mejoradas también le permiten añadir opcionalmente un conjunto inicial de indicadores impulsados por Semrush al crear un mercado.

![Agregue un diálogo de mercado con el país, idioma, sitio de mercado y una opción para agregar mensajes sugeridos con tecnología Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Administrar URL de marca {#manage-brand-urls}

Use la pestaña **URL** para administrar los sitios web asociados con su marca.

Las URL de marca determinan qué sitios web asocia Adobe Brand Visibility con su marca al supervisar la Presencia de marca y generar perspectivas.

Cada URL tiene uno de los siguientes estados:

| Estado | Descripción |
|---|---|
| **Incorporado** | El dominio se ha registrado con Adobe Brand Visibility. Adobe Brand Visibility puede analizar el contenido del sitio, generar oportunidades de optimización en el sitio y conectar funciones basadas en CDN, como el tráfico y el Tráfico de referencia de la agencia. |
| **Sitio no registrado** | La dirección URL está asociada a la marca solo para el seguimiento de citas. Adobe Brand Visibility no analiza el contenido del sitio ni genera oportunidades en el sitio hasta que se incorpora el dominio. |

### Añadir una URL {#add-a-url}

Añada una URL para asociar un sitio web adicional con su marca.

Añadir una dirección URL permite a Adobe Brand Visibility reconocer las citas y menciones de ese sitio web como parte de su Presencia de marca. Sin embargo, al agregar una dirección URL sola, **no** se incorpora al dominio para el análisis de contenido.

Algunos ejemplos son:

* Sitios web regionales
* Sitios web de productos
* Micrositios
* Perfiles sociales
* Fuentes de contenido ganadas

### Incorporación de un dominio {#onboard-a-domain}

Al incorporar un dominio, se registra con Adobe Brand Visibility para el análisis y la optimización de contenido.

Cuando se incorpora un dominio, Adobe Brand Visibility puede:

* Rastree y analice el contenido del sitio web.
* Genere oportunidades de optimización en el sitio.
* Conecte el reenvío de registros de CDN.
* Perspectivas de tráfico y Tráfico de referencia de Surface Agentic.
* Mida el impacto de las optimizaciones implementadas.

Durante la **versión de prueba**, usted incorporó **un dominio** como parte del proceso de activación e incorporación de la versión de prueba. Este dominio se convierte en el sitio web principal utilizado para el análisis de contenido durante toda la prueba.

En la **experiencia mejorada**, puede incorporar dominios adicionales desde la pestaña **URL**. Si una dirección URL muestra **Sitio no registrado**, deberá incorporar el dominio para desbloquear las capacidades de optimización y análisis en el sitio.

>[!NOTE]
>
>Una dirección URL se puede asociar con una marca sin estar integrada. En este estado, Adobe Brand Visibility utiliza la dirección URL para el seguimiento de citas, pero el análisis en el sitio, las oportunidades de optimización y las capacidades basadas en CDN no están disponibles hasta que se incorpora el dominio.

## Administrar conexiones {#manage-connections}

Una vez incorporado un dominio, puede configurar conexiones adicionales para esa dirección URL.

Para administrar conexiones:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione una marca.
1. Abra la ficha **URL**.
1. Seleccione una URL integrada.
1. Haga clic en **Administrar conexiones**.

Las conexiones disponibles dependen de la dirección URL seleccionada.

![Fila de URL integrada con el botón Administrar conexiones resaltado](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Cuadro de diálogo Administrar conexiones con las pestañas Configuración de CDN, Consola de búsqueda de Google y Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuración de la CDN {#cdn-configuration}

Configure su CDN para habilitar el análisis de sitios web y las capacidades de tráfico de IA.

En la pestaña Configuración de CDN, puede:

* Compruebe que Adobe Brand Visibility puede acceder a sus páginas públicas.
* Configure el reenvío de registros de CDN para habilitar el tráfico de agente y las perspectivas de Tráfico de referencia.
* Configure el enrutamiento para admitir implementaciones de optimización basadas en Edge. Consulte [Optimizar en Edge](/help/dashboards/optimize-at-edge/overview.md) para obtener más información.

El estado de la conexión y el progreso de la configuración se muestran para cada capacidad. Para obtener más información, consulte [Reenvío de registros BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Consola de búsqueda de Google {#google-search-console}

Conecte Google Search Console para enriquecer Adobe Brand Visibility con datos de rendimiento de búsqueda.

Después de conectar la cuenta, Adobe Brand Visibility puede utilizar las métricas de la consola de búsqueda de Google para proporcionar un contexto adicional para las oportunidades de optimización y el rendimiento de la búsqueda. Para obtener más información, consulte [Consola de búsqueda de Google](/help/dashboards/customer-configuration.md#google-console).

### Análisis {#analytics}

Conecte su proveedor de análisis para medir el impacto comercial del tráfico impulsado por IA.

Los proveedores admitidos son:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Las integraciones de Analytics permiten crear informes sobre los tráficos de referencia, la participación, las conversiones y los ingresos atribuidos al tráfico generado por IA.

## Administración de alias {#manage-aliases}

Los alias representan nombres alternativos para su marca que pueden aparecer en las respuestas generadas por IA.

Por ejemplo, puede configurar abreviaturas, nombres de productos o variaciones de marca comúnmente utilizadas como alias. Las menciones de estos alias se atribuyen a la marca principal al calcular la Presencia de marca.

![La pestaña Alias de marca no muestra alias configurados](/help/dashboards/assets/brands-management-aliases.png)

## Administrar categorías {#manage-categories}

Las categorías organizan los mensajes para una marca en todos sus mercados. Proporcionan una forma coherente de organizar, filtrar e informar sobre indicadores relacionados, independientemente del mercado en el que se rastrean.

Cada categoría contiene una colección de indicadores agrupados por un tema común.

* En la **experiencia de prueba**, los mensajes se organizan en **Temas**.
* En la **experiencia mejorada**, se cambió el nombre de **Temas** a **Subcategorías**, lo que proporciona una estructura organizativa más flexible y mantiene la misma relación con las Categorías.

Use la ficha **Categorías** para:

* Crear y administrar categorías.
* Crear y administrar temas (prueba) o subcategorías (mejorada).
* Permite ver el número de peticiones de datos asignadas a cada categoría.
* Vea los mercados en los que se realiza un seguimiento de los mensajes de la categoría.

### Crear una categoría {#create-a-category}

Para crear una categoría:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione la marca que desee administrar.
1. Abra la ficha **Categorías**.
1. Seleccione **Agregar categoría**.
1. Introduzca un nombre de categoría.
1. Guarde los cambios.

>[!NOTE]
>
>Las categorías están disponibles en las experiencias de prueba y mejoradas. En la experiencia mejorada, se cambió el nombre de **Temas** a **Subcategorías**. Los temas existentes se conservan y aparecen como subcategorías dentro de su categoría correspondiente después de la actualización.

![Administre su ficha Categorías con una lista de categorías, recuentos de peticiones y mercados](/help/dashboards/assets/brands-management-categories.png)

## Seguimiento de otras marcas {#track-other-brands}

Puede configurar marcas adicionales para proporcionar contexto a la Presencia de marca.

Para cada marca rastreada, especifique:

* Nombre de la marca
* Sitio web

El seguimiento de otras marcas permite a Presencia de marca comparar su rendimiento con el de otras marcas del mismo mercado.

![Pestaña de seguimiento de otras marcas con opciones para cargar un CSV o agregar otra marca](/help/dashboards/assets/brands-management-track-other-brands.png)
