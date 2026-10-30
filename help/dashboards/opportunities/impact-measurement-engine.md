---
title: Motor de medición de impacto
description: Descubra cómo el Motor de medición de impacto valida el impacto en el mundo real de las optimizaciones implementadas a través de Opportunity Workspace.
source-git-commit: a3f5600ea4cd3644b6210c9594eb0fa25c512f9e
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 69%
---

# Motor de medición de impacto

El Motor de medición de impacto valida si una optimización implementada mediante Opportunity Workspace mejoró realmente la visibilidad de su IA y convirtió una recomendación implementada en un resultado medible y verificado.

Para los tipos de oportunidad admitidos, como **Recuperar Visibilidad del contenido, Agregar tabla de contenido y Agregar resúmenes favorables para LLM,** el motor de medición de impacto mide automáticamente el rendimiento de la optimización y muestra los resultados clave en Opportunity Workspace. Cuando se implementa una optimización elegible, Adobe Brand Visibility hace lo siguiente:

1. Registra el rendimiento de línea de base antes de implementar la optimización.
1. Implementa la optimización en las URL seleccionadas.
1. Mide el rendimiento durante un periodo de evaluación fijo.
1. Compara los resultados antes y después de la optimización.
1. Genera un análisis de impacto en Opportunity Workspace.

Este flujo de trabajo proporciona una experiencia de optimización completa, desde la recomendación hasta el impacto medible, con un esfuerzo manual mínimo. [Ver el tutorial de demostración](https://experienceleague.adobe.com/es/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work).

![Tarjeta de estrategia en Opportunity Workspace que muestra resultados clave y proceso de optimización para una estrategia Recuperar visibilidad del contenido completada](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Resumen de rendimiento que muestra valores de línea de base, postoptimización y cambio junto con un gráfico de tendencia de tasa de citas](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Análisis detallado que muestra las métricas de visibilidad del contenido y el desglose de rendimiento de la indicación](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabla de URL con mejor rendimiento y desglose de nuevas URL citadas por plataforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Preguntas frecuentes

**¿Cuánto tiempo tardan las mediciones de optimización?**

Los experimentos de Recuperar visibilidad del contenido suelen completarse en unas dos semanas. Durante este tiempo, el Motor de medición de impacto evalúa continuamente la optimización implementada antes de generar el análisis de impacto.

**¿Cómo debo seleccionar las URL para la optimización?**

Para obtener resultados significativos, se recomienda incluir al menos 20 direcciones URL del filtro *URL de alto potencial* en cada implementación. El filtro *URL con alto potencial* identifica las páginas que tienen más probabilidades de beneficiarse de la optimización. Para Recuperar visibilidad del contenido, estas son páginas que a los agentes de IA les cuesta leer y que tienen tráfico agéntico suficiente para una medición fiable.

Un tamaño de muestra mayor ayuda a tener en cuenta la variabilidad natural de las respuestas de IA y produce resultados más fiables. Para los clientes de prueba, recomendamos implementar un máximo de 50 URL en una sola implementación, siempre que sea posible.

**¿Tengo que usar el filtro de URL de alto impacto para implementar optimizaciones?**

No. Puede optimizar cualquier página. Sin embargo, es más probable que las implementaciones que incluyen *URL con alto potencial* califiquen para la medición de impacto y produzcan resultados significativos.

**¿Cómo mide el Motor de medición de impacto el impacto en la optimización?**

Al implementar una oportunidad compatible como Recuperar visibilidad del contenido, el Motor de medición de impacto genera automáticamente un conjunto específico de indicaciones de medición adaptadas a las URL seleccionadas. Estos indicadores miden el rendimiento actual de las páginas antes de optimizarlas y luego se vuelven a ejecutar durante todo el período posterior a la optimización para cuantificar los cambios en las respuestas de IA.

**¿Dónde puedo ver las indicaciones de medición? ¿Se cuentan para mi cuota de indicaciones?**

Las indicaciones de medición utilizadas para el experimento están disponibles en la estrategia correspondiente de Opportunity Workspace. Estas indicaciones se crean específicamente para el experimento y permanecen activas solo durante el periodo de medición.

Para garantizar una evaluación imparcial, se mantienen separadas de la biblioteca de mensajes, no cuentan para la cuota de mensajes y se retiran automáticamente cuando finaliza el período de medición. Esto garantiza que las métricas de Presencia de marca en curso no se vean afectadas por los experimentos.

**¿Qué tipo de información proporciona el Motor de medición de impacto?**

Para las oportunidades admitidas, el motor de medición de impacto informa principalmente de los cambios en la tasa de citas, junto con perspectivas adicionales, como direcciones URL de alto rendimiento, direcciones URL recién citadas e indicaciones que mostraron un rendimiento mejorado. Estas perspectivas están disponibles en la estrategia correspondiente creada en Opportunity Workspace.

**¿El análisis de impacto proporciona información sobre cada URL en la implementación?**

No. Todas las páginas seleccionadas están optimizadas, pero el Motor de medición de impacto solo puede medir páginas con datos suficientes para producir resultados fiables. El análisis utiliza un subconjunto representativo de las URL implementadas para reflejar el impacto general en la optimización.

**¿Podría afectar la estacionalidad a los resultados del análisis?**

No. El Motor de medición de impacto evalúa un conjunto fijo de indicaciones de medición antes y después de la implementación, lo que garantiza una comparación equitativa. Aunque la estacionalidad puede influir en métricas como el tráfico del sitio web o la popularidad de la página, no afecta a las mejoras en la Tasa de citas o en la Visibilidad del contenido notificadas por el análisis de impacto.

**¿Por qué no veo un análisis de impacto para mi implementación?**

El análisis de impacto solo se genera para las implementaciones aptas. Para cumplir los requisitos, una implementación debe tener estas características:

* Incluya al menos 20 URL del filtro *URL de alto potencial* en una sola implementación.
* Busque una oportunidad compatible, como Recuperar Visibilidad del contenido, Agregar tabla de contenido y Agregar resúmenes aptos para LLM.

Si no se cumplen estos criterios, las páginas se optimizarán, pero es posible que la Estrategia correspondiente con análisis de impacto no se genere en Opportunity Workspace.

**¿Puedo editar mis páginas durante el período de medición?**

Se recomienda evitar cambios de contenido adicionales en las páginas incluidas en la implementación durante el periodo de medición. Mantener estas páginas sin cambios ayuda a garantizar que cualquier mejora medida se pueda atribuir con seguridad a la optimización implementada.
