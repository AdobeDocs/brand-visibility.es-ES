---
title: Integración de Adobe Commerce
description: Aprenda a conectar Adobe Commerce Cloud o en línea, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer o un catálogo de terceros a [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# Conecte su catálogo comercial a [!DNL Adobe Brand Visibility]

Conecte un catálogo comercial a [!DNL Adobe Brand Visibility] para poder revisar las oportunidades del catálogo y administrar las optimizaciones aprobadas. Los pasos de conexión dependen de dónde se administre el catálogo.

## Elija una ruta de conexión

Utilice la tarea que coincida con el origen del catálogo:

[!DNL Adobe Commerce] en infraestructura en la nube o catálogo local, un catálogo [!DNL Adobe Commerce Optimizer] o un catálogo de terceros ingerido en [!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud] o una implementación local o  [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Plataforma de comercio de terceros](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Requisitos previos comunes

Antes de conectar un catálogo, confirme lo siguiente:

- Su organización está aprovisionada para [!DNL Adobe Brand Visibility].
- Sabe a qué marca y vista de tienda conectarse, incluida la dirección URL de la tienda.
- Se puede acceder a los datos de catálogo y de tienda a través de la arquitectura de comercio seleccionada.
- Sabe si está configurando una zona protegida o un entorno de producción, y el catálogo y [!DNL Adobe Brand Visibility] utilizan el entorno deseado.
- Un administrador de Commerce puede proporcionar detalles de acceso específicos de la arquitectura. Para [!DNL Adobe Commerce Optimizer], debe coordinarse con el administrador de cuentas técnico para completar la conexión del inquilino.

## Conecte Adobe Commerce Cloud o el catálogo [!DNL Adobe Commerce as a Cloud Service] localmente {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Configure una conexión de vista de tienda para que [!DNL Adobe Brand Visibility] pueda acceder a su catálogo [!DNL Adobe Commerce]. Tenga preparados la URL de vista de tienda, el ID de entorno, el código de sitio web, el código de tienda y el código de vista de tienda.

1. En [!DNL Adobe Brand Visibility], en el carril izquierdo, vaya a **[!UICONTROL Configuración]** > **[!UICONTROL Administración de marcas]**.
1. Busque la marca que desee configurar y, a continuación, haga clic en su icono de lápiz.

   ![Tarjeta de marca en la administración de marcas con el icono de edición de lápiz resaltado](assets/brand-management-edit-icon.png)

1. Haga clic en **[!UICONTROL Administrar conexiones]**.
1. Select usa la ficha **[!UICONTROL Commerce]** y luego haz clic en **[!UICONTROL Agregar vista de tienda]**.

   ![Formulario de configuración de Commerce con los campos URL de vista de tienda, ID de entorno, código de sitio web, código de tienda y código de vista de tienda](assets/abv-commerce-paas-config.png) necesarios

1. Escriba la **[!UICONTROL URL de vista de tienda]** necesaria.

   Utilice la dirección URL de la vista de tienda. Incluya cualquier prefijo de ruta o configuración regional, como `https://brand.example.com/fr/`.

1. Escriba el **[!UICONTROL Id. de entorno]** necesario, que identifica el entorno [!DNL Adobe Commerce] al que se conecta [!DNL Adobe Brand Visibility].

1. Escriba el **[!UICONTROL código de sitio web]**, el **[!UICONTROL código de tienda]** y el **[!UICONTROL código de vista de tienda]** necesarios.

   Utilice los códigos del sitio web, tienda y vista de tienda que desee conectar.

1. Si es necesario, ingrese **[!UICONTROL Nombre de host]** para su instancia de [!DNL Adobe Commerce].

1. Si es necesario, ingrese el **[!UICONTROL extremo de Adobe Commerce]**, que es la dirección URL de su instancia de [!DNL Adobe Commerce].

1. Escriba la **[!UICONTROL clave API]** utilizada para autenticar solicitudes en las API [!DNL Adobe Commerce].

   Para copiar la clave, haga clic en **[!UICONTROL Copiar]**.

1. Haga clic en **[!UICONTROL Guardar]**.

### Descripciones de campos {#commerce-connection-fields}

| Campo | Descripción |
| --- | --- |
| [!UICONTROL URL de vista de tienda] | Requerido. URL correspondiente a la vista de tienda, incluido cualquier prefijo de configuración regional o de ruta. |
| [!UICONTROL Id. de entorno] | Requerido. Identificador único del entorno [!DNL Adobe Commerce] al que tiene acceso la conexión. |
| [!UICONTROL Código de sitio web] | Requerido. Código para el sitio web [!DNL Adobe Commerce]. |
| [!UICONTROL Código de tienda] | Requerido. Código para el almacén [!DNL Adobe Commerce]. |
| [!UICONTROL Código de vista de tienda] | Requerido. Código para la vista del almacén [!DNL Adobe Commerce]. |
| [!UICONTROL Nombre de host] | Nombre de host de su instancia [!DNL Adobe Commerce]. |
| [!UICONTROL Punto final de Adobe Commerce] | URL de su instancia [!DNL Adobe Commerce]. |
| [!UICONTROL Clave de AP] | Clave de autenticación utilizada para acceder a las API de [!DNL Adobe Commerce]. |

Para quitar una configuración de vista de tienda, abra su entrada y haga clic en **[!UICONTROL Eliminar]**.

### Confirmar la preparación del inquilino y el entorno

- Compruebe que los proyectos de **sandbox** conectados no se mezclan con los datos de **producción** Commerce, a menos que sea intencional.
- Alinee las funciones de **usuario** en Experience Cloud y Commerce para que las personas que aprueben las acciones de implementación tengan los permisos adecuados en ambos lados.

Los enriquecimientos de catálogo aprobados se aplican directamente al catálogo [!DNL Adobe Commerce]. Optimizar en Edge ofrece optimizaciones de PDP a los agentes de IA en la tienda.

## Conecte el catálogo de comercio de Adobe Commerce Optimizer o de terceros

En primer lugar, abra la configuración de Commerce y añada una vista de tienda. A continuación, siga la pestaña que coincida con el origen del catálogo. Para el comercio de terceros, la plataforma de terceros sigue siendo la fuente de verdad y [!DNL Adobe Commerce Optimizer] proporciona el catálogo intermedio utilizado por [!DNL Adobe Brand Visibility].

## Abra la configuración de Commerce {#open-commerce-configuration}

Siga estos pasos para [!DNL Adobe Commerce Optimizer].

1. En [!DNL Adobe Brand Visibility], en el carril izquierdo, vaya a **[!UICONTROL Configuración]** > **[!UICONTROL Administración de marcas]**.
1. Busque la marca que desee configurar y, a continuación, haga clic en su icono de lápiz.

   ![Tarjeta de marca en la administración de marcas con el icono de edición de lápiz resaltado](assets/brand-management-edit-icon.png)

1. Haga clic en **[!UICONTROL Administrar conexiones]**.
1. Select usa la ficha **[!UICONTROL Commerce]** y luego haz clic en **[!UICONTROL Agregar vista de tienda]**.

   ![Configuración de Commerce](assets/abv-commerce-config.png)

1. Escriba la **[!UICONTROL URL de vista de tienda]** (obligatorio).

   Utilice la dirección URL de la tienda para esa vista de tienda, incluido cualquier prefijo de configuración regional o de ruta de acceso (por ejemplo, `https://brand.example.com/` o `https://brand.example.com/fr/`).

1. Escriba el **[!UICONTROL Id. de entorno]** (obligatorio), que identifica el entorno [!DNL Adobe Commerce Optimizer] al que [!DNL Adobe Brand Visibility] debe conectarse.
1. Opcional: establezca un número máximo de caracteres para los nombres o descripciones de productos seleccionando **[!UICONTROL Limitar el número máximo de caracteres para el nombre de producto]** y **[!UICONTROL Limitar el número máximo de caracteres para la descripción de producto]**, o ambos, y después introduciendo los límites.

1. Haga clic en **[!UICONTROL Guardar]** para guardar la configuración.

Después de guardar, espere a que se complete cualquier **sincronización inicial** o trabajo de validación antes de depender de los resultados del catálogo o de la auditoría para esa vista de almacén.

Para quitar una configuración de vista de tienda, abre esa entrada y haz clic en **[!UICONTROL Eliminar]**.

### Descripciones de campos

| Campo | Descripción |
| --- | --- |
| [!UICONTROL URL de vista de tienda] | La dirección URL pública de la vista de almacén [!DNL Adobe Brand Visibility] debe tratarse como en el ámbito de los flujos de trabajo de catálogo y auditoría. |
| [!UICONTROL Id. de entorno] | Identificador único del entorno [!DNL Adobe Commerce] al que tiene acceso la conexión. |
| Límite de caracteres del nombre del producto | Recuento máximo de caracteres opcional para las sugerencias de nombres de productos generadas. |
| Límite de caracteres de descripción de producto | Recuento máximo de caracteres opcional para las sugerencias de descripción de producto generadas. |

### Confirmar la preparación del inquilino y el entorno

- Compruebe que los proyectos de **sandbox** conectados no se mezclan con los datos de **producción** Commerce, a menos que sea intencional.
- Alinee las funciones de **usuario** en Experience Cloud y Commerce para que las personas que aprueben las acciones de implementación tengan los permisos adecuados en ambos lados.

1. Confirme que el catálogo está disponible y sincronizado en [!DNL Adobe Commerce Optimizer].
1. Escriba la **[!UICONTROL URL de vista de tienda]** para la tienda y haga clic en **[!UICONTROL Guardar]**.
1. Póngase en contacto con el administrador de cuentas técnico para conectar el catálogo [!DNL Adobe Commerce Optimizer] a su inquilino [!DNL Adobe Brand Visibility] y, a continuación, compruebe que los datos del catálogo y de la tienda estén disponibles.

Los enriquecimientos de catálogo aprobados se almacenan en [!DNL Adobe Commerce Optimizer] como una capa. Optimizar en Edge ofrece optimizaciones de PDP a los agentes de IA en la tienda.

## Pasos siguientes

Después de conectar su [!DNL Adobe Commerce] en la nube o de forma local, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer] o un catálogo de terceros a [!DNL Adobe Brand Visibility], podrá desbloquear las oportunidades de catálogo y listado de páginas de productos.

- [Oportunidad de enriquecimiento de catálogo](./opportunities/enrich-product-catalog.md)
- [Oportunidad de página de detalles del producto](./opportunities/enrich-product-detail-pages.md)
