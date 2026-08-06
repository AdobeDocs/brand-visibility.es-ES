---
title: Integración de Adobe Analytics
description: Aprenda a conectar Adobe Analytics con Adobe Brand Visibility para medir la detección basada en IA, la participación en el sitio y los resultados empresariales en el panel de Tráficos de referencia.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: 958
ht-degree: 64%

---


# Integración de Adobe Analytics

La integración de Adobe Analytics conecta Adobe Brand Visibility con los datos de Adobe Analytics de su organización para que pueda medir cómo la detección impulsada por IA se traduce en participación real en el sitio web y resultados comerciales. Una vez finalizado el proceso de integración, los datos estarán disponibles en el panel de control **Tráfico de referencia** en la pestaña **Impacto en la empresa**.

Al vincular datos de análisis con perspectivas de visibilidad de IA, Adobe Brand Visibility le ayuda a realizar el seguimiento:

* Participación del usuario en páginas referenciadas por IA.
* Señales de conversión vinculadas a los procesos de descubrimiento de la IA.
* Impacto en el rendimiento de las optimizaciones GEO.

Esta integración tiende un puente entre la medición de la visibilidad de la IA y el análisis del rendimiento empresarial. Ahora, los equipos pueden ver no solo dónde aparece la marca en las respuestas de la IA, sino también qué ocurre después de que los usuarios lleguen.

## Disponibilidad {#availability}

>[!IMPORTANT]
>
>La integración de Adobe Analytics se incluye en la oferta de Adobe Brand Visibility de pago. Los clientes que utilicen la versión de prueba gratuita no podrán conectar Adobe Analytics hasta que actualicen a una oferta de pago.

## Conectar Adobe Analytics con el panel de control de tráfico de referencia {#connect}

El flujo de conexión empieza desde el panel de control [Tráfico de referencia](/help/dashboards/referral-traffic.md) de la siguiente manera:

1. Abra el panel de control [Tráfico de referencia](/help/dashboards/referral-traffic.md). La vista predeterminada es **Datos del tráfico**.

1. Seleccione la pestaña **Impacto en la empresa**. Si no hay ningún proveedor de análisis conectado, aparecerá un banner: **Conectar para ver el impacto en la empresa**, con **Conectar con Analytics**.

   ![Tráfico de referencia, ficha Impacto empresarial con Conectar para ver banner de Impacto empresarial](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Seleccione **Conectarse a Analytics**, que le dirigirá automáticamente a **Brands Management > Analytics**. En el selector de proveedores de Analytics, seleccione **Conectar Adobe Analytics**.

   ![Selector de proveedor de Analytics en la administración de marcas con Adobe Analytics, Google Analytics 4 y Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. En **Credenciales**, introduzca el **ID de cliente** y el **Secreto de cliente**, y a continuación seleccione **Verificar y continuar**. Tenga en cuenta lo siguiente:

   * **Verificar y continuar** solo está disponible cuando ambos campos se han completado.
   * Tras una verificación satisfactoria, se cargarán los grupos de informes.
   * Utilice el **ID de cliente** y el **Secreto de cliente** de una [cuenta técnica](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/) que tenga acceso al grupo de informes que necesita.

1. En **Configuración**, elija un **Grupo de informes**.

   Cuando se selecciona un grupo de informes, Adobe Brand Visibility carga las opciones de **URL de la página Dimension** disponibles para ese grupo de informes.

1. Elija una **dimensión de URL de página** (lista de dimensiones específicas del grupo) y, a continuación, seleccione **Guardar y habilitar**.

   * **Dimensión de URL de página** permanece deshabilitada hasta que se seleccione un grupo de informes y se carguen las dimensiones.
   * **Guardar y habilitar** solo está disponible después de seleccionar una dimensión de URL de página.

1. Después de guardarla, la configuración debería mostrar el estado **Conectado**. Puede volver al panel de control de tráfico de referencia con **Ir al panel de control de tráfico de referencia**. En **Tráfico de referencia** en la pestaña **Impacto en la empresa**, el estado debería aparecer como **Conectado a Adobe Analytics**.

### Después de conectarse {#after-connect}

* Adobe Brand Visibility rellena **las últimas cuatro semanas** y **el calendario actual hasta la fecha**.
* Después de rellenarse, los datos se actualizan **diariamente** con una extracción del **día completo anterior**.

>[!NOTE]
>
>El relleno puede tardar un par de horas en completarse.

## Consulte Impacto empresarial en acción

La visibilidad de la IA es solo parte de la historia. Para comprender si sus esfuerzos de optimización están impulsando los resultados empresariales, debe saber qué sucede después de que los visitantes llegan al sitio.

Este vídeo presenta la vista **Impacto en la empresa**, que combina Adobe Brand Visibility con Adobe Analytics para mostrar cómo el tráfico referido a IA se traduce en participación, conversiones e ingresos, lo que le ayuda a medir el verdadero valor de su presencia de IA.

>[!VIDEO](https://video.tv.adobe.com/v/3492508/?captions=spa&learn=on){transcript=true}

## Funcionamiento {#how-it-works}

### Configuración

Durante la configuración, puede definir qué grupo de informes y qué dimensión de página utiliza Adobe Brand Visibility para la ingesta de Adobe Analytics. La dimensión de la página puede ser la asignación `variables/page` estándar o una `eVar` personalizada, dependiendo de su grupo de informes.

### Cómo se identifica el tráfico de LLM

El tráfico originado en LLM se identifica mediante el uso del [Tipo de referente: herramientas de IA conversacional](https://experienceleague.adobe.com/es/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools) de Adobe Analytics.

### Datos ingeridos {#data-ingested}

Adobe Brand Visibility incorpora los siguientes datos:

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

Este conjunto de datos alimenta las perspectivas de Adobe Brand Visibility para:

* Rendimiento del tráfico LLM a nivel de página.
* Rendimiento del referente en las distintas fuentes de LLM.
* Tendencias regionales y a nivel de dispositivo.
* Resultados comerciales posteriores.

## Preguntas frecuentes {#faq}

P: ¿Está disponible la integración de Adobe Analytics durante la versión de prueba?

No. La integración solo está disponible para clientes de Adobe Brand Visibility de pago.

P: ¿Qué datos se recopilan o almacenan?

Consulte el capítulo [Datos ingeridos](#data-ingested) anterior. Adobe Brand Visibility funciona con métricas agregadas de las API de Adobe Analytics autorizadas por su organización, no con los datos sin procesar en el nivel de visita.

P: ¿Cómo se ingieren los datos?

Su organización autoriza a Adobe Brand Visibility a consultar las API de Adobe Analytics. El tráfico de referencia alineado con las fuentes de LLM se consume a través de esas API.

P: ¿Con qué frecuencia se actualizan los datos?

Los datos se actualizan **diariamente** (día anterior completo después de que se complete el relleno).

P: ¿Los datos sin procesar en el nivel de visita se almacenan en Adobe Brand Visibility?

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
