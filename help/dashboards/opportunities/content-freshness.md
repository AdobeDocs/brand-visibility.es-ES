---
title: Actualización del contenido
description: Descubra cómo Adobe Brand Visibility identifica las publicaciones de blog informativas obsoletas y le ayuda a revisar e implementar párrafos de apertura actualizados.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a21d531c6f1d460368819b3f6610006208b0fbea
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---

# Actualización del contenido

Los motores de búsqueda y los motores de respuesta de IA favorecen el contenido actualizado. Cuando una publicación de blog informativa pasa meses sin una actualización, puede caer en las clasificaciones de búsqueda, ser citada con menos frecuencia en respuestas generadas por IA y enviar menos tráficos de referencia a su sitio. Content Freshness encuentra sus entradas de blog informativas obsoletas y les da a cada una una una actualización con mejoras GEO, por ejemplo, incluyendo la palabra clave objetivo y un enlace de producto relevante, sin cambiar cuál es el significado de la publicación. Admite tanto SEO (clasificación en la búsqueda tradicional) como GEO (optimización generativa del motor: citado por los motores de respuesta de IA).

## Requisitos para utilizar la actualización de contenido

La actualización del contenido está disponible actualmente para los clientes que cumplen **los tres** requisitos siguientes:

- **Tamaño del sitio web:** Su sitio web tiene menos de 10.000 páginas.
- **Tipo de negocio:** Usted opera un negocio que no es de comercio electrónico.
- **Contenido del blog:** Su sitio web incluye un blog.

Estos requisitos determinan la idoneidad para la actualización del contenido. Dentro de un sitio web elegible, las sugerencias se centran en páginas de blogs informativos, como se describe a continuación.

>[!NOTE]
>
>La implementación solo está disponible para las sugerencias aptas en los sitios configurados para la implementación de Adobe Experience Manager as a Cloud Service. Debe tener los permisos necesarios para actualizar el contenido afectado.

## ¿Qué páginas son el enfoque principal?

Adobe Brand Visibility clasifica las páginas del sitio por intención de búsqueda, de modo que el esfuerzo se dirige a donde tiene más impacto. Content Freshness se centra en páginas de blogs informativos: publicaciones escritas para responder a una pregunta o explicar un tema. Estas son las páginas a las que la gente y los motores de respuesta de IA recurren para obtener información, por lo que mantenerlos al día es importante para la visibilidad. No se incluyen las páginas de productos, páginas de aterrizaje ni páginas de utilidades como las listas de autores y categorías.

## Cómo se selecciona una página obsoleta para la optimización

1. **Buscar la última actualización real.** Adobe Brand Visibility lee varias señales de &quot;última actualización&quot; que publica el sitio para determinar la fecha más confiable:
   - Fechas en la propia página: datos estructurados (schema.org dateModified), etiquetas meta y fechas visibles de &quot;Actualizado el&quot; en el cuerpo de la publicación. Se omiten las fechas de las barras laterales, las listas de publicaciones relacionadas y los pies de página.
   - La fecha de la última modificación de los informes del servidor web.
   - La fecha del último mod del mapa del sitio XML.

   Adobe Brand Visibility utiliza la fuente más fiable disponible. Si esa fuente muestra más de una fecha, se utiliza la más antigua, por lo que una modificación menor en otra parte de la página no oculta contenido obsoleto. Si una página muestra únicamente su fecha de publicación original, se utiliza esa fecha.
2. **Ignorar reediciones en todo el sitio.** Cuando la mayor parte del sitio parece haberse actualizado a la vez (al menos el 70 % de las páginas del mapa del sitio en el mismo periodo de 30 días), esto suele significar una nueva publicación o migración de CMS en lugar de actualizaciones de contenido real. En ese caso, las fechas del servidor y del mapa del sitio se reservan, por lo que una nueva publicación masiva no puede hacer que las páginas obsoletas parezcan nuevas.
3. **Marcar páginas obsoletas.** Una página se considera obsoleta cuando su última actualización real tiene más de 90 días. Las páginas sin fecha no se marcan, a menos que una nueva publicación en todo el sitio borre sus fechas. Esas páginas siguen marcadas para que se revisen.
4. **Elija lo que desea actualizar.** Adobe Brand Visibility actualiza el párrafo de apertura del post, que establece el contexto para los lectores, motores de búsqueda y motores de respuesta de IA.

## Qué formas actualiza cada

- **Palabra clave principal:** Adobe Brand Visibility agrupa las páginas en clústeres de temas en función de las búsquedas a las que sirven. El clúster al que pertenece una publicación proporciona su palabra clave principal, por lo que la actualización refuerza el tema para el que la página ya es relevante. Los nombres de las marcas (suyos o de sus competidores) y los términos de baja calidad se filtran. Si una publicación no pertenece a ningún grupo de temas, se omite en lugar de utilizar una palabra clave adivinada.
- **Intención de búsqueda:** en páginas de conversión, como páginas de producto y de aterrizaje, un párrafo de apertura actualizado no es lo que mueve la aguja, por lo que esas páginas no se actualizan. La actualización de contenido se centra en las páginas de blog informativas. En este caso, el contenido actual coincide con lo que esperan los buscadores y los motores de respuesta de IA, y el vínculo del producto añadido guía a los lectores hacia las páginas que convierten.
- **Vínculo de producto interno:** Adobe Brand Visibility agrega un vínculo desde el párrafo actualizado a una de las páginas de producto o servicio relevantes, conectando el contenido informativo con las páginas que convierten. Selecciona el vínculo en función del tema que se ajuste primero, luego el valor empresarial y la demanda de búsqueda, y luego la naturalidad con que se lee el vínculo en la frase. Si el párrafo ya vincula a una página de producto adecuada, ese vínculo se mantiene. Cada vínculo está etiquetado como relevante o necesita revisarse.

## Qué se entrega

Un párrafo de apertura actualizado que mantiene sus frases, voz, longitud, hechos y vínculos existentes, y agrega solamente la palabra clave principal y el vínculo del producto. Sigue las directrices de marca cuando se proporcionan y el idioma que ya utiliza nunca se trata como un problema.

Cada actualización se revisa automáticamente antes de que la vea. Debe ser seguro, coherente con los hechos en el original, sobre el tema y mantener todos sus vínculos originales. También se puntúa en el uso de palabras clave, la calidad de escritura, la fidelidad al original y el ajuste del vínculo. Una actualización que no se completa recibe un intento más. Cada sugerencia muestra:

- Un nivel de calidad: **Listo para la corrección automática** (listo para implementar tal cual) o **Necesita revisión** (vale la pena echarle un vistazo antes de implementar). Las actualizaciones que no cumplen la barra de calidad nunca se muestran. Una sugerencia es &quot;listo para autocorrección&quot; solo cuando su vínculo del producto es relevante y puntúa en la parte superior de cada medida. Una sugerencia sin vínculo de producto puede llegar a &quot;Necesita revisión&quot; como máximo.
- El vínculo del producto y su etiqueta (relevante o necesita revisión).
- La palabra clave principal y la clasificación de búsqueda actual de la página para ella.

Las sugerencias se priorizan según la demanda de búsqueda del tema (el más alto primero) y el tiempo transcurrido desde la última actualización (el más antiguo primero), de modo que las mayores oportunidades aparezcan en la parte superior.

## Revisión e implementación

Para cada sugerencia, puede:

- **Edite antes de implementar:** puede ajustar el párrafo actualizado antes de implementarlo. La edición se guardará junto con la sugerencia original. Para proteger el sitio, una edición solo puede contener texto y los vínculos sugeridos. La implementación permanece deshabilitada para una edición que no se puede aplicar de forma segura, por ejemplo, cuando es demasiado larga, contiene otro formato o la sugerencia se ha vuelto a generar desde que realizó la edición.
- **Implementar en AEM as a Cloud Service:** se pueden implementar las sugerencias &quot;Listo para revisión automática&quot; y &quot;Necesita revisión&quot;. Adobe Brand Visibility realiza el menor cambio posible en AEM, lo prueba en una copia del sitio y confirma que el texto actualizado aparece en la página representada antes de aplicarlo al sitio activo.

## Implementar la optimización

La actualización de contenido aplica actualizaciones aprobadas directamente al contenido de la página en Adobe Experience Manager. Actualiza el campo de contenido que contiene el párrafo de apertura, por lo que la actualización se convierte en parte del contenido creado, en lugar de en una versión independiente ofrecida en el perímetro de.

La implementación solo está disponible para las sugerencias aptas en los sitios configurados para la implementación de Adobe Experience Manager as a Cloud Service. Debe tener los permisos necesarios para actualizar el contenido afectado.

1. Seleccione las sugerencias que desee aplicar.
2. Seleccione **Implementar optimizaciones**.
3. Revise las actualizaciones seleccionadas en el cuadro de diálogo de revisión de la implementación.
4. Seleccione **Implementar en el origen** para enviar las actualizaciones.

>[!NOTE]
>
>La implementación de una optimización de actualización de contenido actualiza el entorno de creación de AEM. No publica automáticamente los cambios en el sitio activo.

### Revisión de los cambios en AEM

Compruebe el resultado de la implementación para cada sugerencia seleccionada. Si no se pudo aplicar una sugerencia, revise el motivo del informe antes de intentarlo de nuevo. Seleccionar varias sugerencias no significa que cada actualización se haya implementado correctamente.

Después de una implementación correcta, abra la página afectada en AEM Author. Revise el párrafo de apertura actualizado en el contexto de la página completa, incluido su texto, el uso de palabras clave y cualquier vínculo de producto o servicio.

### Publicación del contenido actualizado

Cuando esté satisfecho con la actualización, siga su flujo de trabajo habitual de revisión, aprobación y publicación de AEM.

Hasta que se publique el contenido actualizado, la actualización permanece en el entorno de creación. Una vez publicada, pasa a formar parte de la página pública. Las actualizaciones de contenido de Source están disponibles tanto para las personas como para los agentes de IA, en lugar de limitarse a los agentes de IA.

Abra la página pública para confirmar que el párrafo actualizado sea visible. Los motores de búsqueda y los motores de respuesta de IA pueden tardar algún tiempo en descubrir la actualización publicada.

### Reversión de una actualización

Al revertir una actualización, se restaura el contenido anterior en AEM Author. Revise el párrafo restaurado antes de publicarlo.

Si la actualización ya se ha publicado, publique el contenido restaurado mediante el flujo de trabajo habitual de AEM, de modo que el cambio también se refleje en el sitio activo. La restauración del contenido solo en el autor no actualiza la página publicada.
