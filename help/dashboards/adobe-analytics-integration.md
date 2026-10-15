---
title: Integración de Adobe Analytics
description: Aprenda a conectar Adobe Analytics con Adobe Brand Visibility para medir el descubrimiento impulsado por IA, la participación en el sitio y los resultados empresariales en el panel de control Tráfico de referencia.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 100%
---

# Integración de Adobe Analytics

La integración de Adobe Analytics conecta Adobe Brand Visibility con los datos de Adobe Analytics de su organización para que pueda medir cómo el descubrimiento impulsado por IA se traduce en una participación real en el sitio web y en resultados empresariales. Una vez finalizado el proceso de integración, los datos estarán disponibles en el panel de control **Tráfico de referencia** en la pestaña **Impacto en la empresa**.

Al vincular los datos de Analytics con la información de visibilidad de IA, Adobe Brand Visibility le ayuda a llevar el seguimiento de lo siguiente:

* Participación del usuario en páginas referenciadas por IA.
* Señales de conversión vinculadas a los procesos de descubrimiento de la IA.
* Impacto en el rendimiento de las optimizaciones GEO.

Esta integración tiende un puente entre la medición de la visibilidad de la IA y el análisis del rendimiento empresarial. Ahora, los equipos pueden ver no solo dónde aparece la marca en las respuestas de la IA, sino también qué ocurre después de que los usuarios lleguen.

## Disponibilidad {#availability}

>[!IMPORTANT]
>
>La integración de Adobe Analytics está incluida en la oferta de pago de Adobe Brand Visibility. Los clientes que utilicen la versión de prueba gratuita no podrán conectar Adobe Analytics hasta que actualicen a una oferta de pago.

## Conectar Adobe Analytics con el panel de control de tráfico de referencia {#connect}

El flujo de conexión empieza desde el panel de control [Tráfico de referencia](/help/dashboards/referral-traffic.md) de la siguiente manera:

### Antes de comenzar {#before-you-start}

* La integración de Adobe Analytics requiere la oferta de pago de Adobe Brand Visibility.
* Inicie sesión con una cuenta de Adobe que tenga acceso a Adobe Analytics en la misma organización de IMS que el sitio que está configurando.
* El acceso al producto Adobe Analytics debe incluir el grupo de informes que desea conectar.
* Debe tener permiso para administrar la configuración en Adobe Brand Visibility.

No es necesario crear un proyecto de Adobe Developer Console ni proporcionar una cuenta técnica, un ID de cliente ni un Secreto de cliente. Adobe Brand Visibility utiliza el inicio de sesión de Adobe existente para descubrir las empresas y los grupos de informes de Adobe Analytics a los que ya tiene acceso.

1. Abra el panel de control [Tráfico de referencia](/help/dashboards/referral-traffic.md). La vista predeterminada es **Datos del tráfico**.

1. Seleccione la pestaña **Impacto en la empresa**. Si no hay ningún proveedor de análisis conectado, aparecerá un banner: **Conectar para ver el impacto en la empresa**, con **Conectar con Analytics**.

   ![Tráfico de referencia, pestaña Impacto comercial con el banner Conéctese para ver el impacto comercial](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Seleccione **Conectarse a Analytics**, que le dirigirá automáticamente a **Administración de marcas > Analytics**. En el selector de proveedores de Analytics, seleccione **Conectar Adobe Analytics**.

   ![Selector de proveedor de Analytics en Administración de marcas, con Adobe Analytics, Google Analytics 4 y Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Seleccione **Conectar con Adobe Analytics**. Si el sistema se lo indica, inicie sesión con la cuenta de Adobe que tiene acceso a la organización de IMS del sitio y a los grupos de informes de Adobe Analytics.

   ![Paso de conexión de Adobe Analytics con el botón Conectar con Adobe Analytics](/help/dashboards/assets/brands-management-analytics-connect.png)

1. Si hay más de una compañía de Adobe Analytics disponible a través de su cuenta, seleccione la compañía propietaria del grupo de informes que necesita y, a continuación, seleccione **Continuar**. Si solo hay una empresa elegible disponible, Adobe Brand Visibility omite este paso.

   ![Selector de empresa de Adobe Analytics mostrando las empresas disponibles](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. Revise las sugerencias de **Grupo de informes** y la **Dimensión de URL de página** y, a continuación, seleccione **Guardar y habilitar**. Tenga en cuenta lo siguiente:

   * Adobe Brand Visibility preselecciona los valores recomendados cuando es posible; puede cambiar cualquiera de las selecciones realizadas.
   * La dimensión de **Página** estándar está disponible como valor predeterminado.
   * Si elige un grupo de informes diferente, Adobe Brand Visibility carga las opciones de dimensión de página disponibles para ese grupo.

   ![Pantalla de revisión de Grupo de informes y Dimensión de URL de página, con la opción Guardar y habilitar](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. Después de guardar, la configuración muestra el estado **Conectado**. Puede volver al panel de control de tráfico de referencia con **Ir al panel de control de tráfico de referencia**. En **Tráfico de referencia** en la pestaña **Impacto en la empresa**, el estado debería aparecer como **Conectado a Adobe Analytics**.

   ![Configuración de Adobe Analytics mostrando el estado Conectado, el grupo de informes y la dimensión de URL de página](/help/dashboards/assets/brands-management-analytics-connected.png)

### Si faltan su compañía o grupo de informes {#troubleshooting}

El flujo de conexión refleja el acceso de Adobe Analytics existente del usuario que ha iniciado la sesión; no concede acceso adicional.

* Confirme que ha iniciado sesión con la cuenta de Adobe y la organización de IMS correctas.
* Solicite a un administrador de producto Adobe Analytics o un administrador del sistema que verifique su asignación de productos, sus permisos de perfil de productos y el acceso a los grupos de informes.
* Después de cambiar el acceso, cierre la sesión y vuelva a iniciarla si es necesario. A continuación, seleccione otra vez **Conectar con Adobe Analytics**.

### Después de conectarse {#after-connect}

* Adobe Brand Visibility rellena las **últimas cuatro semanas naturales completas** y la **semana natural actual hasta la fecha**.
* Después de rellenarse, los datos se actualizan **diariamente** con una extracción del **día completo anterior**.

>[!NOTE]
>
>El relleno puede tardar un par de horas en completarse.

## Consulte Impacto empresarial en acción

La visibilidad de la IA es solo parte de la historia. Para saber si su esfuerzo de optimización está impulsando los resultados empresariales, debe saber qué sucede después de que los visitantes llegan al sitio.

Este vídeo presenta la vista **Impacto comercial**, que combina Adobe Brand Visibility con Adobe Analytics para mostrar cómo el tráfico referenciado por IA se traduce en participación, conversiones e ingresos, lo que le ayuda a medir el verdadero valor de su presencia de IA.

>[!VIDEO](https://video.tv.adobe.com/v/3492508/?captions=spa&learn=on){transcript=true}

## Funcionamiento {#how-it-works}

### Configuración

Durante la configuración, debe definir qué grupo de informes y dimensión de página utiliza Adobe Brand Visibility para la ingesta de datos de Adobe Analytics. La dimensión de la página puede ser la asignación `variables/page` estándar o una `eVar` personalizada, dependiendo de su grupo de informes.

### Cómo se identifica el tráfico de LLM

El tráfico originado en LLM se identifica mediante el uso del [Tipo de referente: herramientas de IA conversacional](https://experienceleague.adobe.com/es/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools) de Adobe Analytics.

### Datos ingeridos {#data-ingested}

Adobe Brand Visibility ingiere los siguientes datos:

**Dimensiones**

* Dominio del referente
* Tipo de referente
* País
* Tipo de dispositivo
* Dimensión de página seleccionada

**Métricas**

* Vistas de la página
* Visitas
* Visitantes
* Entradas
* Salidas
* Rechazos
* Visitas a una sola página
* Tiempo dedicado
* Carros de compras
* Incorporaciones al carro de compras
* Eliminaciones del carro de compras
* Visualizaciones del carro de compras
* Cierres de compra
* Pedidos
* Ingresos
* Unidades

### Cómo utiliza Adobe Brand Visibility estos datos

Este conjunto de datos alimenta la información de Adobe Brand Visibility para:

* Rendimiento del tráfico LLM a nivel de página.
* Rendimiento del referente en las distintas fuentes de LLM.
* Tendencias regionales y a nivel de dispositivo.
* Resultados comerciales posteriores.

## Preguntas frecuentes {#faq}

P: ¿Está disponible la integración de Adobe Analytics durante la versión de prueba?

No. Esta integración solo está disponible para los clientes de pago de Adobe Brand Visibility.

P: ¿Qué datos se recopilan o almacenan?

Consulte el capítulo [Datos ingeridos](#data-ingested) anterior. Adobe Brand Visibility funciona con métricas agregadas de las API de Adobe Analytics autorizadas por su organización, no con los datos sin procesar a nivel de visita.

P: ¿Cómo se ingieren los datos?

Su organización autoriza a Adobe Brand Visibility a consultar las API de Adobe Analytics. El tráfico de referencia alineado con las fuentes de LLM se consume a través de esas API.

P: ¿Con qué frecuencia se actualizan los datos?

Los datos se actualizan **diariamente** (día anterior completo después de que se complete el relleno).

P: ¿Se almacenan los datos sin procesar a nivel de visita en Adobe Brand Visibility?

No. Solo se utilizan métricas **agregadas** para comprender los patrones y tendencias del tráfico.

P: ¿Se almacenan direcciones URL completas, cadenas de consulta o el contenido de página?

Se pueden introducir las direcciones URL completas que se utilizan para la dimensión de página seleccionada; las cadenas de consulta y el contenido de página no se introducen para esta integración.

P: ¿Se almacenan los identificadores de usuario (ECID, dirección IP, ID de cookie)?

No.

P: ¿Durante cuánto tiempo se conservan los datos?

Tenga en cuenta que las políticas de retención pueden evolucionar. Actualmente, los datos se almacenan indefinidamente.

P: ¿Los datos se cifran en tránsito y en reposo?

Actualmente, los datos se cifran en tránsito y no en reposo. Esto puede cambiar en futuras actualizaciones.

P: ¿Los datos históricos se rellenan?

Sí. Una vez completada correctamente la configuración, se rellenarán los datos de las cuatro últimas semanas naturales y de la semana natural actual. Consulte también [Después de conectarse](#after-connect).
