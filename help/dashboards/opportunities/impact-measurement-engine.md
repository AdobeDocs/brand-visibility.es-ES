---
title: Motor de medición de impacto
description: Descubra cómo el motor de medición de impacto valida el impacto en el mundo real de las optimizaciones implementadas a través de Opportunity Workspace.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# Motor de medición de impacto

El motor de medición de impacto valida si una optimización implementada mediante Opportunity Workspace mejoró realmente la visibilidad de su IA, convirtiendo una recomendación implementada en un resultado mensurable y verificado.

Para los tipos de oportunidad admitidos, como **Recuperar Visibilidad del contenido**, el motor de medición de impacto mide automáticamente el rendimiento de la optimización y muestra los resultados clave en Opportunity Workspace. Cuando se implementa una optimización elegible, Adobe Brand Visibility:

1. Registra el rendimiento de línea de base antes de implementar la optimización.
1. Implementa la optimización en las direcciones URL seleccionadas.
1. Mide el rendimiento durante un periodo de evaluación fijo.
1. Compara los resultados antes y después de la optimización.
1. Genera un análisis de impacto en Opportunity Workspace.

Este flujo de trabajo proporciona una experiencia de optimización completa, desde la recomendación hasta el impacto medible, con un esfuerzo manual mínimo.

![Tarjeta de estrategia en Opportunity Workspace que muestra resultados clave y proceso de optimización para una estrategia de Visibilidad del contenido de recuperación completada](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Resumen de rendimiento que muestra valores de línea de base, post-optimización y cambio junto con un gráfico de tendencia de tasa de citas](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Análisis detallado que muestra las métricas de Visibilidad del contenido y el desglose de rendimiento del indicador](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabla de ejecutantes de URL principales y nuevas URL citadas desglosadas por plataforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Preguntas frecuentes

**¿Cuánto tiempo tardan las mediciones de optimización?**

Los experimentos de Visibilidad del contenido de recuperación suelen completarse en unas dos semanas. Durante este tiempo, Impact Measurement Engine evalúa continuamente la optimización implementada antes de generar el análisis de impacto.

**¿Cómo debo seleccionar las direcciones URL para la optimización?**

Para obtener resultados significativos, recomendamos incluir al menos 20 direcciones URL del filtro *URL de alto impacto* en cada implementación. El filtro *URL de alto impacto* identifica las páginas que tienen más probabilidades de beneficiarse de la optimización. Para la Visibilidad del contenido de recuperación, estas son páginas que los agentes de IA luchan por leer y que tienen tráfico agéntico suficiente para una medición confiable.

Un tamaño de muestra mayor ayuda a tener en cuenta la variabilidad natural de las respuestas de IA y produce resultados más fiables. Para los clientes de prueba, recomendamos implementar un máximo de 50 direcciones URL en una sola implementación, siempre que sea posible.

**¿Tengo que usar el filtro de direcciones URL de alto impacto para implementar optimizaciones?**

No. Puede optimizar cualquier página. Sin embargo, es más probable que las implementaciones que incluyen *direcciones URL de alto impacto* califiquen para la medición de impacto y produzcan resultados significativos.

**¿Cómo mide el motor de medición de impacto el impacto en la optimización?**

Al implementar una oportunidad compatible como Recuperar Visibilidad del contenido, el motor de medición de impacto genera automáticamente un conjunto específico de indicadores de medición adaptados a las direcciones URL seleccionadas. Estos indicadores miden el rendimiento actual de las páginas antes de optimizarlas y luego se vuelven a ejecutar durante todo el período posterior a la optimización para cuantificar los cambios en las respuestas de IA.

**¿Dónde puedo ver las indicaciones de medición? ¿Se cuentan para mi cuota de mensajes?**

Las solicitudes de medición utilizadas para el experimento están disponibles en la estrategia correspondiente de Opportunity Workspace. Estos indicadores se crean específicamente para el experimento y permanecen activos solo durante el periodo de medición.

Para garantizar una evaluación imparcial, se mantienen separadas de la biblioteca de mensajes, no cuentan para la cuota de mensajes y se retiran automáticamente cuando finaliza el período de medición. Esto garantiza que las métricas de Presencia de marca en curso no se vean afectadas por los experimentos.

**¿Qué tipo de información proporciona el motor de medición de impacto?**

Para implementaciones de Visibilidad del contenido de recuperación, el motor de medición de impacto informa principalmente de los cambios en la tasa de citas y la Visibilidad del contenido, junto con perspectivas adicionales, como direcciones URL de alto rendimiento, direcciones URL recién citadas y mensajes que mostraron un rendimiento mejorado. Estas perspectivas están disponibles en la estrategia correspondiente creada en Opportunity Workspace.

**¿El análisis de impacto proporciona información sobre cada URL en la implementación?**

No. Todas las páginas seleccionadas están optimizadas, pero el motor de medición de impacto solo puede medir páginas con datos suficientes para producir resultados fiables. El análisis utiliza un subconjunto representativo de las direcciones URL implementadas para reflejar el impacto general en la optimización.

**¿Podría afectar la estacionalidad a los resultados del análisis?**

No. El motor de medición de impacto evalúa un conjunto fijo de indicadores de medición antes y después del despliegue, lo que garantiza una comparación de manzanas a manzanas. Aunque la estacionalidad puede influir en métricas como el tráfico del sitio web o la popularidad de la página, no afecta a las mejoras en la Tasa de citas o en la Visibilidad del contenido notificadas por el análisis de impacto.

**¿Por qué no veo un análisis de impacto para mi implementación?**

El análisis de impacto solo se genera para las implementaciones aptas. Para calificar, una implementación debe:

* Incluir al menos 20 URL del filtro *URL de alto impacto*
* Busque una oportunidad compatible, como Recuperar Visibilidad del contenido.

Si no se cumplen estos criterios, las páginas se optimizarán, pero es posible que no se genere un análisis de impacto.

**¿Puedo editar mis páginas durante el período de medición?**

Se recomienda evitar cambios de contenido adicionales en las páginas incluidas en la implementación durante el periodo de medición. Mantener estas páginas sin cambios ayuda a garantizar que cualquier mejora medida se pueda atribuir con seguridad a la optimización implementada.
