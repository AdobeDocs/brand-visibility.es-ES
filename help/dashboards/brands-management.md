---
title: Administración de marcas
description: Aprenda a utilizar la administración de marcas para crear marcas, configurar mercados, administrar direcciones URL y conexiones, y organizar indicaciones.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 100%
---

# Administración de marcas

La administración de marcas es el lugar central para configurar y administrar las marcas que monitoriza en Adobe Brand Visibility. Desde ahí puede crear marcas, configurar los mercados donde se monitoriza su marca, administrar sitios web y alias, organizar indicaciones y rastrear otras marcas en su mercado.

Cada Presencia de marca, Estrategia de indicaciones, Biblioteca de indicaciones y Oportunidad en Adobe Brand Visibility está asociada a una marca.

![Página de administración de marcas enumerando marcas activas y pendientes](/help/dashboards/assets/brands-management-overview.png)

## Crear una marca {#create-a-brand}

Una marca representa la empresa, el producto o la organización que desea monitorizar en las respuestas generadas por IA.

Durante la experiencia de prueba, debe crear una sola marca como parte de la incorporación. Las ediciones mejoradas admiten la creación y administración de varias marcas desde la Administración de marcas.

Para crear una marca, haga lo siguiente:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione **Crear marca**.
1. Introduzca el nombre de la marca.
1. De manera opcional, añada una descripción.
1. Seleccione el sector.
1. Asocie la marca a un sitio web.
1. Seleccione **Crear**.

También puede guardar una marca como **Pendiente** antes de activarla si requiere alguna revisión adicional.

![Añada un asistente de marca que muestre el paso Conceptos básicos con el nombre de marca, la descripción y el sector](/help/dashboards/assets/brands-management-create-brand.png)

## Configuración de mercados {#configure-markets}

Los mercados definen dónde mide Adobe Brand Visibility su Presencia de marca.

Cada mercado incluye:

* País o región
* Idioma
* Sitio web

Puede configurar varios mercados para cada marca para monitorizar cómo aparece su marca en diferentes regiones e idiomas.

Las ediciones mejoradas también le permiten añadir opcionalmente un conjunto de indicaciones inicial con tecnología de Semrush, al crear un mercado.

![Añada un cuadro de diálogo de mercado con el país, idioma, sitio de mercado y una opción para añadir indicaciones sugeridas con tecnología de Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Administración de URL de marca {#manage-brand-urls}

Use la pestaña **URL** para administrar los sitios web asociados con su marca.

Las URL de marca determinan qué sitios web asocia Adobe Brand Visibility con su marca a la hora de monitorizar la Presencia de marca y generar datos.

Cada URL tiene uno de los siguientes estados:

| Estado | Descripción |
|---|---|
| **Incorporado** | El dominio se ha registrado con Adobe Brand Visibility. Adobe Brand Visibility puede analizar el contenido del sitio, generar oportunidades de optimización en el sitio y conectar capacidades basadas en CDN, como Tráfico agéntico y Tráfico de referencia. |
| **Sitio no registrado** | La dirección URL está asociada con la marca solo para el seguimiento de las citas. Adobe Brand Visibility no analiza el contenido del sitio ni genera oportunidades en el sitio hasta que se incorpora el dominio. |

### Adición de una URL {#add-a-url}

Añada una URL para asociar un sitio web adicional con su marca.

Añadir una dirección URL permite a Adobe Brand Visibility reconocer las citas y menciones de ese sitio web como parte de su Presencia de marca. Sin embargo, la adición de una sola dirección URL **no** incorpora el dominio para el análisis de contenido.

Algunos ejemplos son:

* Sitios web regionales
* Sitios web de productos
* Micrositios
* Perfiles sociales
* Fuentes de contenido obtenido

### Incorporación de un dominio {#onboard-a-domain}

Al incorporar un dominio, se registra con Adobe Brand Visibility para el análisis de contenido y la optimización.

Cuando se incorpora un dominio, Adobe Brand Visibility puede:

* Rastrear y analizar el contenido del sitio web.
* Generar oportunidades de optimización en el sitio.
* Conectar el reenvío de registros de CDN.
* Presentar los datos de Tráfico agéntico y Tráfico de referencia.
* Medir el impacto de las optimizaciones implementadas.

Durante la **versión de prueba**, se incorpora **un dominio** como parte del proceso de incorporación y activación de la versión de prueba. Este dominio se convierte en el sitio web principal utilizado para el análisis de contenido durante todo el período de prueba.

En la **experiencia mejorada**, puede incorporar dominios adicionales desde la pestaña **URL**. Si una dirección URL muestra **Sitio no registrado**, deberá incorporar el dominio para desbloquear las capacidades de optimización y análisis en el sitio.

>[!NOTE]
>
>Una dirección URL se puede asociar con una marca que no esté incorporada. En este estado, Adobe Brand Visibility utiliza la dirección URL para el seguimiento de citas, pero el análisis en el sitio, las oportunidades de optimización y las capacidades basadas en CDN no están disponibles hasta que se incorpora el dominio.

## Administrar conexiones {#manage-connections}

Una vez incorporado un dominio, puede configurar conexiones adicionales para esa dirección URL.

Para administrar conexiones, haga lo siguiente:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione una marca.
1. Abra la pestaña **URL**.
1. Seleccione una URL incorporada.
1. Haga clic en **Administrar conexiones**.

Las conexiones disponibles dependen de la dirección URL seleccionada.

![Fila de URL incorporadas con el botón Administrar conexiones resaltado](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Cuadro de diálogo Administrar conexiones con las pestañas Configuración de CDN, Google Search Console y Análisis](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuración de CDN {#cdn-configuration}

Configure su CDN para habilitar el análisis de sitios web y las capacidades de tráfico de IA.

En la pestaña Configuración de CDN, puede:

* Comprobar que Adobe Brand Visibility puede acceder a sus páginas públicas.
* Configurar el reenvío de registros de CDN para habilitar los datos de Tráfico agéntico y Tráfico de referencia.
* Configurar el enrutamiento para admitir implementaciones de optimización basadas en Edge. Para obtener más información, consulte [Optimizar en Edge](/help/dashboards/optimize-at-edge/overview.md).

El estado de la conexión y el progreso de la configuración se muestran para cada capacidad. Para obtener más información, consulte [Reenvío de registros BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Consola de búsqueda de Google {#google-search-console}

Conecte Google Search Console para enriquecer Adobe Brand Visibility con datos de rendimiento de búsqueda.

Después de conectar la cuenta, Adobe Brand Visibility puede utilizar las métricas de Google Search Console para proporcionar un contexto adicional para las oportunidades de optimización y el rendimiento de la búsqueda. Para obtener más información, consulte [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Análisis {#analytics}

Conecte su proveedor de análisis para medir el impacto comercial del tráfico impulsado por IA.

Los proveedores admitidos son:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Las integraciones de Analytics permiten crear informes sobre tráfico de referencia, participación, conversiones e ingresos atribuidos al tráfico generado por IA.

## Administración de alias {#manage-aliases}

Los alias representan nombres alternativos para su marca que pueden aparecer en las respuestas generadas por IA.

Por ejemplo, puede configurar abreviaturas, nombres de productos o variaciones de marca comúnmente utilizadas como alias. Las menciones de estos alias se atribuyen a la marca principal cuando se calcula la Presencia de marca.

![Pestaña Alias de marca sin ningún alias configurado](/help/dashboards/assets/brands-management-aliases.png)

## Administración de categorías {#manage-categories}

Las categorías organizan las indicaciones para una marca en todos sus mercados. Proporcionan una forma coherente de organizar, filtrar e informar sobre indicaciones relacionadas, independientemente del mercado en el que se rastrean.

Cada categoría contiene una colección de indicaciones agrupadas por un tema común.

* En la **experiencia de prueba**, las indicaciones se organizan dentro de **Temas**.
* En la **experiencia mejorada**, se cambió el nombre de **Temas** a **Subcategorías**, lo que proporciona una estructura organizativa más flexible pero manteniendo la misma relación con las Categorías.

Use la pestaña **Categorías** para:

* Crear y administrar categorías.
* Crear y administrar temas (versión de prueba) o subcategorías (versión mejorada).
* Ver el número de indicaciones asignadas a cada categoría.
* Ver los mercados en los que se realiza el seguimiento de las indicaciones de la categoría.

### Creación de una categoría {#create-a-category}

Para crear una categoría:

1. Vaya a **Configuración** > **Administración de marcas**.
1. Seleccione la marca que desee administrar.
1. Abra la pestaña **Categorías**.
1. Seleccione **Añadir categoría**.
1. Introduzca un nombre de categoría.
1. Guarde los cambios.

>[!NOTE]
>
>Las categorías están disponibles tanto en las experiencias de prueba como mejorada. En la experiencia mejorada, se cambió el nombre de **Temas** a **Subcategorías**. Los temas existentes se conservan y aparecen como subcategorías dentro de su categoría correspondiente después de la actualización.

![Pestaña de administración de categorías con una lista de categorías, recuentos de indicaciones y mercados](/help/dashboards/assets/brands-management-categories.png)

## Seguimiento de otras marcas {#track-other-brands}

Puede configurar marcas adicionales para proporcionar contexto a la Presencia de marca.

Para cada marca rastreada, especifique:

* Nombre de la marca
* Sitio web

El seguimiento de otras marcas permite a Presencia de marca comparar su rendimiento con el de otras marcas del mismo mercado.

![Pestaña de seguimiento de otras marcas con opciones para cargar un CSV o añadir otra marca](/help/dashboards/assets/brands-management-track-other-brands.png)
