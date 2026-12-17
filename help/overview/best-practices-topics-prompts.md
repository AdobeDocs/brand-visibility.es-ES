---
title: Prácticas recomendadas para categorías, temas, indicaciones y otros
description: Optimice las perspectivas de LLM al configurar las categorías, los temas, las indicaciones y otras marcas para rastrear, incluyendo a la competencia, para la monitorización de marcas personalizadas y el análisis de contenido estratégico.
feature: Best Practices, Customer Configuration
autotag-review: '2026-07-15T17:42:20.391Z'
TQID: 'https://experienceleague.adobe.com/nnLohajbU-fogbmBfGE5PUzdsoTJ5fjwW-ruVTjOWtM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: addf009e-030a-4310-8534-776a3e62ed48
    internal-label: Customer lifecycle
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: 9945af6b609ca568011b6a959f583cd1ed3a6bf4
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 86%
---
# Prácticas recomendadas para configurar categorías, temas, indicaciones y otras marcas que seguir

En esta sección se describen las prácticas recomendadas para decidir cómo desea configurar las categorías, los temas, las indicaciones y otras marcas que seguir. Además, incluye información sobre la biblioteca de indicaciones del sector, que Adobe desarrolló con una amplia investigación con expertos del sector.

Esta configuración es un primer paso fundamental. Lo que decida ahora determina cómo se adapta la información a su contexto empresarial. El modo en que los cambios en las categorías afectan a los datos históricos depende de la versión de Adobe Brand Visibility que utilice:

* **Prueba:** Si cambia las categorías de solicitud, pueden perderse datos históricos.
* **Pagado (con tecnología Semrush):** Las actualizaciones de categorías y etiquetas conservan el identificador de solicitud y los datos históricos, siempre que no elimine ni vuelva a agregar solicitudes.

>[!NOTE]
>
>Las etiquetas personalizadas ahora están disponibles generalmente para clientes de pago (con tecnología de Semrush). Las etiquetas personalizadas son el método recomendado para organizar y agrupar indicadores, reemplazando categorías y subcategorías heredadas. Para obtener más información, consulte [Administrar etiquetas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags).

En el tablero [[!UICONTROL Brands Management]](/help/dashboards/brands-management.md) se define cómo se supervisa y analiza la marca en la plataforma Adobe Brand Visibility.

Aquí puede personalizar categorías (como unidades de negocio o líneas de productos), realizar un seguimiento de otras marcas y añadir alias de mención de la marca para capturar todas las variaciones de su marca en las indicaciones. Esta configuración garantiza que la plataforma adapte las perspectivas a su contexto empresarial, lo que permite una visibilidad precisa, tráfico y análisis de oportunidades.

De forma predeterminada, cada organización empieza con una marca activa y marcas sugeridas adicionales entre las que elegir.

![Administración de marcas: navegación por las aplicaciones (experiencia centrada en las marcas)](/help/assets/brand-centric-experience/llmo-app-shell.png)

![Administración de marcas: información general sobre la configuración](/help/assets/brand-centric-experience/brands-management-configuration.png)

Para configurar los temas y las indicaciones de una marca específica, utilice el panel de control **Biblioteca de indicaciones**.

<!-- Add link to Prompt Library page when available-->

![Administración de indicaciones](/help/assets/brand-centric-experience/prompts-management.png)

## Biblioteca de indicaciones del sector

Para empezar a utilizar indicaciones y temas, Adobe ha creado una biblioteca de indicaciones del sector, que se desarrolló con una amplia investigación de expertos del sector y análisis del comportamiento de la búsqueda por IA en más de 6000 clientes. Esta biblioteca identifica los temas y las indicaciones más relevantes en función de las tendencias específicas del sector, los objetivos comerciales validados y los patrones de búsqueda de clientes reales.

Para usar la biblioteca de indicaciones del sector, haga lo siguiente:

1. Vaya al panel de control **Biblioteca de indicaciones**.
1. Seleccione **Descargar Biblioteca de indicaciones** para descargar el archivo de la biblioteca de Adobe Brand Visibility.
1. Revise los **temas** e **indicaciones** sugeridas para la industria de su marca en la pestaña correspondiente y elija las opciones que sean más relevantes.
1. Revise la **columna fase de Recorrido del cliente** para ver las opciones de solicitud en todo el ciclo de vida del cliente (por ejemplo, la detección para la conversión a retención). La fase inicial/parte superior de las indicaciones de embudo son de alta prioridad, pero también hay que tener en cuenta las opciones de fase posterior para fomentar la retención, habilitar la asistencia al cliente, etc.
1. Modifique los temas o las indicaciones según sea necesario para lograr los objetivos y las metas antes de cargar los temas y las indicaciones en Adobe Brand Visibility (por ejemplo, añada el nombre de su marca/producto o la terminología coherente con la marca). Las indicaciones se pueden añadir a Adobe Brand Visibility manualmente o con la carga masiva mediante la plantilla *.csv* proporcionada.

<!--![Industry prompt library download](/help/assets/best-practices/download-prompts.png) - add screenshot to steps-->

>[!TIP]
>
> Utilice una combinación de indicaciones específicas del dominio recomendadas por Adobe Brand Visibility durante la configuración inicial y la Biblioteca de indicaciones de la industria para depurar la estrategia de indicaciones.

### Fundación de investigación de la biblioteca de indicaciones

La biblioteca de indicaciones del sector se desarrolló a través de una iniciativa de investigación integral que combina lo siguiente:

* **Conocimiento del cliente:** análisis del comportamiento y las preferencias de la búsqueda por IA en más de 6000 clientes.
* **Experiencia del sector:** perspectivas de expertos en los sectores automotriz, servicios financieros, atención médica, telecomunicaciones y viajes.
* **Perspectivas basadas en datos:** identificación de temas de alto impacto y patrones de consulta que impulsan la participación y conversión de los clientes.

Temas principales buscados por clientes en todos los sectores:

* **Automóvil:** resolución de problemas de automóviles, comparación de vehículos y financiación/leasing.
* **Servicios financieros:** investigación de productos financieros.
* **Atención médica:** búsqueda de síntomas o problemas de salud, comparación de opciones de tratamiento, comprensión de los resultados de laboratorio o los términos médicos.
* **Telecomunicaciones:** comparación de planes, condiciones y promociones de contratos, comprobación del servicio en el área local.
* **Viajes:** preparación, investigación y reserva de viajes.

Tendencias del cliente en la búsqueda por IA y comportamiento de las indicaciones en las herramientas LLM:

* Los clientes prefieren hacer preguntas en lugar de utilizar palabras clave al utilizar las herramientas de búsqueda LLM.
* Utilizan principalmente herramientas de búsqueda LLM para la investigación y el descubrimiento en las primeras etapas.
* Los clientes tienden a mencionar una marca o un nombre de producto específico en sus indicaciones.

## Prácticas recomendadas para categorías

Las categorías permiten organizar el contenido en unidades de negocio estratégicas o agrupaciones lógicas. Representan la acción de compartimentar el contenido y una estructura organizativa de nivel superior.

Al decidir cómo configurar categorías, debe tener en cuenta sus objetivos y quién debe actuar en función de lo que esté informando.

>[!IMPORTANT]
>
> Asegúrese de que las categorías estén configuradas correctamente desde el principio. El modo en que los cambios en las categorías afectan a los datos históricos depende de la versión de Adobe Brand Visibility que utilice:
>
> * **Prueba:** Si cambia las categorías de solicitud, pueden perderse datos históricos.
> * **Pagado (con tecnología Semrush):** Las actualizaciones de categorías y etiquetas conservan el identificador de solicitud y los datos históricos, siempre que no elimine ni vuelva a agregar solicitudes.

>[!NOTE]
>
>Para los clientes de pago (con tecnología de Semrush), las etiquetas personalizadas suelen estar disponibles y son el método recomendado para organizar y agrupar mensajes, sustituyendo las categorías y subcategorías heredadas. Para obtener más información, consulte [Administrar etiquetas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags).

A continuación se muestra una descripción general de los tipos de enfoques que puede adoptar y cuándo elegir un enfoque concreto:

| Enfoque | Descripción | Ventaja |
|---------|----------|---------|
| Unidad estratégica de negocio (UEN) | Utilice este enfoque si su organización está dividida en pérdidas y ganancias (por ejemplo, consumidores, empresas, servicios). | Obtendrá informes claros por línea de negocio y una delimitación de responsabilidades más sencilla. |
| Directorio de nivel superior del sitio web (DIR_URL) | Utilícelo si la arquitectura de información del sitio refleja la propiedad (/products/, /support/, /docs/, /news/). | Puede alinearse con la forma en que los equipos publican y mantienen el contenido. |
| Categoría (o servicio) de producto | Utilícelo si vende un catálogo (SKU/servicios). | Obtendrá vistas de surtidos, análisis de brechas y respuestas a “qué categoría necesita contenido”. |

La forma de decidir cómo se configuran las categorías se basa en una pregunta: **¿Quién debe actuar sobre el informe?**

* Si es un *líder de la empresa*, elija el enfoque **UEN**.
* Si es un *propietario de contenidos/web*, elija el enfoque **DIR_URL**.
* Si es un *administrador de comercialización/ofertas*, elija el enfoque de **categoría de producto/servicio**.

<!--How do you pick a region? Or is that handled differently?-->

![Incorporación de categorías en Adobe Brand Visibility](/help/assets/best-practices/create-category1.png)

>[!IMPORTANT]
>
> * Elija un enfoque y manténgase fiel a él.
> * Solo puede tener **un** modelo de categoría por cuenta o marca. No combine **UEN** y **DIR_URL** al mismo tiempo.

<!--Can you mix Product/Service with these?-->

Ejemplo:

| Tipo de sitio | Categoría | Ejemplos de taxonomía de temas |
|---------|----------|---------|
| Empresas con varios negocios | UEN | Conjunto de pequeñas intenciones (procedimientos, solución de problemas, comparación, precios, política) |
| Sitio con gran cantidad de documentación/asistencia técnica | DIR_URL | Procedimientos, solución de problemas, referencia, notas de la versión |
| Catálogo de comercio electrónico/servicios | Producto/servicio | Comparación, opiniones, precios/disponibilidad, procedimientos, solución de problemas |

## Prácticas recomendadas para temas

Los temas le ayudan a comprender la intención del usuario: le muestran lo que este quiere. Le permiten agrupar las indicaciones con una intención de usuario similar. Es como si agrupara indicaciones relevantes.

>[!IMPORTANT]
>
>Los temas son universales en **todas** las categorías, lo que significa que se mantienen constantes independientemente de la categoría a la que estén asignados. Representan grupos de preguntas o indicaciones que comparten una intención común.

A la hora de decidir los temas, desea crear una lista breve y sencilla (entre 6 y 12 como máximo). Por ejemplo:

* Productos y servicios
* Procedimientos (configuración/uso)
* Solución de problemas (errores/problemas)
* Comparación (X frente a Y; “mejor... para...”)
* Opiniones y valoraciones
* Precios y disponibilidad
* Política y garantía
* Contacto de atención al cliente
* Corporativo/noticias (si realmente lo necesita)

![Incorporación de temas en Adobe Brand Visibility](/help/assets/best-practices/add-new-topic1.png)

A la hora de crear la lista, tenga en cuenta lo siguiente:

* ¿Puede alguien comprender el tema en cinco segundos a partir del texto de la indicación? Si no es así, cambie el nombre o simplifíquelo.
* ¿La corrección de diferentes temas será responsabilidad de un equipo? Si es así, ha elegido temas útiles.

<!-- Last bullet point does not make sense. Clarification needed. Also not sure what is meant by "editor"?-->

Algunas sugerencias útiles adicionales:

* Emplee el conocimiento de su empresa o sitio para definir temas que se ajusten a los objetivos estratégicos de su marca.
* Considere cómo se compara su marca con otras dentro de temas específicos.

>[!IMPORTANT]
>
> * Mantenga los temas basados en intenciones, no en la organización.
> * No añada categorías o filtros para marcas/no marcas/zonas geográficas, ya que puede filtrar específicamente por esto en el panel de control **[!UICONTROL Presencia de marca]**.
> * Los temas se distribuyen en varias categorías. **No puede** definir temas únicos para cada categoría.
> * **Puede** haber una sola indicación en varios temas o categorías.

## Prácticas recomendadas para las indicaciones

Las indicaciones identifican las preguntas o consultas específicas que los clientes formulan y que pueden afectar a su empresa. Son las preguntas o consultas reales que los usuarios introducen en los LLM.

Asegúrese de revisar y actualizar las indicaciones regularmente para asegurarse de que se alineen con las necesidades del cliente y los objetivos de la empresa.

Prácticas recomendadas para las indicaciones:

* Agrupe indicaciones similares en función de lo que pregunten las personas.
* Céntrese en las indicaciones que sean más importantes para sus clientes.
* Compruebe si su marca tiene una buena posibilidad de que se le mencione en relación con determinadas indicaciones.

>[!TIP]
>
>* Puede utilizar herramientas como Adobe Brand Visibility y Google Search Console con filtros de expresiones regulares (regex) para identificar las estructuras de preguntas comunes (por ejemplo, “cómo”, “qué”, “cuándo”, “dónde”) y descubrir qué términos utilizan las personas al visitar su sitio web.
>* Para saber qué indicaciones son relevantes para su sitio/marca, utilizar los datos de búsqueda del sitio, las preguntas frecuentes en las páginas de resultados de los motores de búsqueda o incluso preguntar directamente a los bots de chat de LLM qué preguntas podrían hacer los clientes sobre su marca.

## Prácticas recomendadas para el seguimiento de otras marcas

Realizar un seguimiento de otras marcas le permite monitorizar la visibilidad y las menciones en las respuestas de LLM en busca de indicaciones y temas que son importantes para su empresa.

[!UICONTROL **Otras marcas que rastrear**] está disponible en **Administración de marcas** > **Seguimiento del mercado** y le permite añadir otras, incluyendo competidores, para seguir su visibilidad en indicaciones y temas específicos.

Con el seguimiento de otras marcas, puede descubrir con qué frecuencia se mencionan estas junto con su marca en diferentes regiones y categorías y comparar su visibilidad con la suya propia.

>[!TIP]
>
>Revise periódicamente las menciones y citas de la competencia o de otras personas para identificar las áreas en las que su marca puede mejorar.

## Más información

* [Administración de marcas](/help/dashboards/brands-management.md) es donde configura sus categorías y otras marcas que rastrear.
* [Administrar etiquetas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags) describe cómo los clientes de pago crean y asignan etiquetas personalizadas para organizar y agrupar las solicitudes.
* [Administración de mensajes](/help/dashboards/prompt-management.md) es donde se configuran los temas y mensajes.
* [Prácticas recomendadas en Adobe Brand Visibility](/help/tutorials/best-practices.md) describe las prácticas recomendadas en la optimización de LLM

