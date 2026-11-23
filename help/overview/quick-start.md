---
title: Inicio rápido
description: Aprenda a incorporar su marca y dominio, activar la versión de prueba y completar la configuración de Adobe Brand Visibility (antes LLM Optimizer).
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# Inicio rápido

Para empezar a usar Adobe Brand Visibility, complete el proceso de incorporación. A continuación, personalice las categorías, los temas y las indicaciones, configure el reenvío de registros de CDN y abra los [paneles de control](/help/dashboards/dashboards-overview.md) para obtener información más detallada.

>[!NOTE]
>
>LLM Optimizer ha evolucionado hasta convertirse en Adobe Brand Visibility, donde combina las capacidades de optimización de Adobe con el conocimiento de mercado de Semrush en un único flujo de trabajo. Los clientes ahora pueden pasar sin problemas de comprender dónde tienen brechas de visibilidad de IA para priorizar oportunidades e implementar optimizaciones que mejoren la visibilidad de su marca.


## Experiencia centrada en la marca {#brand-centric-experience}

De forma predeterminada, los clientes acceden a una interfaz específica, centrada en la marca con una configuración basada en la incorporación. En esta interfaz, cada organización empieza con una marca activa y marcas sugeridas adicionales entre las que elegir. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Información general sobre la incorporación

El proceso de incorporación comienza con la incorporación de su dominio y su nombre de marca. Cada parte del recorrido de incorporación se detalla a continuación junto con sugerencias útiles sobre cómo empezar a utilizar Adobe Brand Visibility lo antes posible.

### Permitir que Adobe Brand Visibility acceda a páginas públicas

Para ofrecer contenido preciso y recomendaciones técnicas, Adobe Brand Visibility requiere acceso a sus páginas públicas. Esto se logra a través de un rastreador interno seguro (agente de usuario de Spacecat/1.0) y el servicio de inteligencia artificial aplicada al contenido.

El servicio de inteligencia artificial aplicada al contenido analiza el contenido disponible públicamente para crear una base de conocimiento que potencia capacidades como oportunidades de preguntas frecuentes, verificación de datos de reclamaciones de marca y recomendaciones de contenido.

#### Requisitos de configuración

* Agregue el agente de usuario `Spacecat/1.0` a la lista de permitidos del archivo robots.txt del sitio o a las reglas de administración del tráfico de bots.
* Lista de permitidos las direcciones IP y los intervalos CIDR que se enumeran a continuación en la configuración de su CDN, cortafuegos o administración del tráfico de bots para permitir que los servicios de Adobe Brand Visibility accedan a sus páginas públicas.
* Asegúrese de que las páginas públicas no estén bloqueadas en el nivel de dominio o CDN. El acceso restringido puede impedir que Adobe Brand Visibility analice el contenido y genere perspectivas y recomendaciones de optimización.

#### Direcciones IP para lista de permitidos

Para garantizar que Adobe Brand Visibility pueda acceder a su contenido público, haga una lista de permitidos de las siguientes direcciones IP e intervalos CIDR:

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### Solución de problemas de acceso

Si la visibilidad del contenido aparece baja en el panel o faltan las recomendaciones esperadas, compruebe que Adobe Brand Visibility tenga acceso a las páginas públicas.El acceso restringido es una causa común de la indexación incompleta y puede afectar a funciones como las preguntas frecuentes, las oportunidades de comprobación de datos de reclamaciones de marca y las recomendaciones de contenido.

Además, asegúrese de que el agente de usuario `Spacecat/1.0` y las direcciones IP arriba indicadas estén permitidas por las configuraciones de control de acceso aplicables al sitio.

## Paso 1: Añadir el nombre de marca y dominio {#step-1-onboard-your-domain}

Para empezar a utilizar Adobe Brand Visibility, primero active la versión de prueba (si cumple los requisitos) e incorpore su nombre de marca y dominio.

### Active la versión de prueba

El flujo de activación es diferente según el producto de Adobe.

#### Clientes de AEM Cloud

Para activar la versión de prueba, como cliente de AEM Cloud, puede realizar las siguientes acciones:

* Vaya a [Experience Hub](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) y utilice la tarjeta Anuncio del producto para activar Adobe Brand Visibility. Después de seleccionar **Probar Adobe Brand Visibility**, se le redirigirá a [https://abv.adobe.com](https://abv.adobe.com). Inicie sesión a través de IMS y, a continuación, introduzca un dominio y un nombre de marca para iniciar el proceso de incorporación.
* O vaya directamente a [https://abv.adobe.com](https://abv.adobe.com) e inicie sesión.

![Versión de prueba de Adobe Brand Visibility](/help/overview/assets/llm-trial.png)

#### Adobe Analytics y Adobe Customer Journey Analytics

En el caso de los clientes de Adobe Analytics y Adobe Customer Journey Analytics, aparecerá un banner en la página principal de Experience Cloud.

![Página principal de Experience Cloud con el banner Iniciar la versión de prueba de Adobe Brand Visibility](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Puede activar la versión de prueba de una de las siguientes maneras:

* Seleccione **Iniciar la versión de prueba de Adobe Brand Visibility** en el banner.
* O vaya directamente a [https://abv.adobe.com](https://abv.adobe.com) e inicie sesión.

Cuando la versión de prueba esté activa, prosiga con la incorporación del nombre de marca y el dominio.

>[!NOTE]
>
> * **Versión de prueba gratuita:** los clientes de AEM Cloud y Adobe Analytics/Customer Journey Analytics pueden usar la versión de prueba gratuita de Adobe Brand Visibility.
> * **Los clientes que activen la versión de prueba a partir del 1 de abril de 2026** pueden utilizar hasta 100 indicaciones y un dominio y pueden implementar optimizaciones en un máximo de 50 URL para un único tipo de oportunidad.
> * **Los clientes que activaron la versión de prueba antes del 1 de abril de 2026** continuarán teniendo acceso a hasta 200 indicaciones de acuerdo con los términos existentes.
>
>El uso más allá de los límites incluidos requiere un acuerdo de licencia independiente. El acceso se proporciona “tal cual” y “según disponibilidad”, y Adobe puede modificarlo, limitarlo o eliminarlo en cualquier momento. Póngase en contacto con el representante de su cuenta para obtener más información.

#### Incorporar el nombre de marca y dominio

Incorpore su nombre de marca y dominio para empezar a utilizar Adobe Brand Visibility.

1. Introduzca su nombre de marca y el dominio asociado.

   * Debe ser el dominio principal en el que desea analizar y optimizar el contenido.

1. Complete la incorporación.

   * Cuando lo haya enviado, Adobe Brand Visibility empezará a analizar su dominio y a generar perspectivas.

>[!NOTE]
>Las indicaciones añadidas recientemente no aparecerán en el [panel de control Visibilidad de la marca](/help/dashboards/brand-visibility-overview.md) hasta que se complete el procesamiento.

>[!NOTE]
>El dominio que proporcionó será utilizado por todas las personas de su organización y no se podrá cambiar.

Se generará un pequeño conjunto de categorías, temas e indicaciones durante la fase de incorporación. El análisis de la presencia de marca de esas indicaciones estará disponible poco después de que se haya incorporado el sitio.

La posibilidad de implementar optimizaciones en el perímetro también está disponible. Más información en [Optimizar en Edge: preguntas frecuentes](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

Asimismo, configure el [reenvío de registros de CDN](#step-4) para el análisis de tráfico. Adobe Brand Visibility requiere datos sobre la Presencia de marca e información del tráfico agéntico y de referencia para identificar las oportunidades y ofrecer recomendaciones específicas que mejoren la visibilidad basada en la IA.

### Clientes que no son de AEM Cloud

Cuando la organización haya concluido el acuerdo empresarial, se le incorporará a Adobe Brand Visibility con el dominio seleccionado por la organización. Cuando finalice la incorporación, inicie sesión en [https://abv.adobe.com](https://abv.adobe.com)

## Paso 2: Personalizar categorías, temas e indicaciones {#step-2-customize-categories-topics-and-prompts}

Una vez incorporado el sitio, podrá ver el análisis de Presencia de marca en función del pequeño conjunto de indicaciones que se generaron automáticamente durante la fase de incorporación. A partir de ahora, podrá personalizar las categorías, los temas y las indicaciones de su marca.

### Categorías, temas e indicaciones de la experiencia centrada en la marca

Puede añadir categorías, temas e indicaciones de la siguiente manera:

* **Categorías**: vaya a **Administración de marcas** y haga clic en **Categorías**. Las categorías se definen a nivel global y se aplican a todas las marcas en Administración de marcas.

  ![Administración de marcas con categorías en la navegación](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Temas e indicaciones**: vaya a **Administración de indicaciones** para crear temas e indicaciones, incluidas las indicaciones para una marca específica.

>[!NOTE]
>Las indicaciones exactas que solicite a los LLM no están disponibles porque estos no las revelan.

>[!NOTE]
>
> Para obtener información detallada sobre cómo configurar las categorías, temas e indicaciones, consulte la página [Prácticas recomendadas para configurar categorías, temas e indicaciones](/help/overview/best-practices-topics-prompts.md).

## Paso 3: Información sobre la Presencia de marca

Una vez incorporado el dominio, obtendrá información inicial en la vista Presencia de marca en función de las indicaciones que se generaron automáticamente durante la incorporación. Una vez que haya personalizado sus propias categorías, temas e indicaciones, Adobe Brand Visibility activará automáticamente el análisis de Presencia de marca en función de las indicaciones que haya proporcionado, y los resultados estarán disponibles al cabo de 24 horas.

Vaya a **Presencia de marca** y seleccione una marca para la que desee ver la Presencia de marca mediante el menú desplegable de marca. También puede ver la visibilidad de la marca a un nivel de **Todas las marcas** con esta experiencia.

## Paso 4: Proporcionar información para el reenvío de registros de CDN {#step-4}

Para obtener información sobre el tráfico agéntico y el tráfico de referencia, registre el reenvío de registros de CDN para que Adobe Brand Visibility pueda leer sus registros de acceso.

### Reenvío de registros de CDN

Puede añadir información de reenvío de registros de CDN desde **Administración de marcas** de la siguiente manera: abra **Administración de marcas** y haga clic en la etiqueta **CDN**.

![Administración de marcas: reenvío de registros de CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Para obtener más información sobre el reenvío de registros al utilizar una CDN administrada por el cliente (BYOCDN), consulte [Información general sobre el reenvío de registros BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md)


## Paso 5: Explorar paneles de control y realizar acciones

Después de proporcionar información para el Reenvío de registros de CDN, puede acceder al panel deseado desde la sección de navegación a la izquierda.

* Vea la [vista Visibilidad de la marca](/help/dashboards/brand-visibility-overview.md) y su puntuación de visibilidad y realice un seguimiento de su rendimiento en relación con otras marcas.
* Explore los paneles de control [Tráfico agéntico](/help/dashboards/agentic-traffic.md) y [Tráfico de referencia](/help/dashboards/referral-traffic.md), si se ha configurado el reenvío de registros de CDN.
* Usar [Oportunidades](/help/dashboards/opportunities-overview.md) para identificar contenido y mejoras técnicas.
* Exportar datos y colaborar con su equipo o invitar a su compañero de trabajo para que utilice el producto.

Por último, para comprender completamente las capacidades de Adobe Brand Visibility, debería explorar todos los [paneles de control](/help/dashboards/dashboards-overview.md) disponibles.

