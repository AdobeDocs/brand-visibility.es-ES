---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# Fragmentos

## Comprobación del estado del enrutamiento en Adobe Brand Visibility {#verify-routing-status-in-ui}

El estado del enrutamiento de tráfico también se puede comprobar en la IU de Adobe Brand Visibility. Vaya a **Configuración del cliente** y seleccione la pestaña **Configuración de la CDN**.

![Implementar optimizaciones en agentes de IA: completado](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## Permitir Optimizar en Edge mediante reglas de cortafuegos (opcional) {#waf-allowlist-setup}

Si su CDN utiliza un WAF o un administrador de bots:

* Incluya el agente de usuario de `*AdobeEdgeOptimize/1.0*` en la lista de permitidos de su WAF o administrador de bots para que el servicio Optimizar en Edge pueda recuperar el contenido de origen.
* Si el cortafuegos requiere una verificación adicional más allá del agente de usuario, genere un secreto (por ejemplo, `openssl rand -hex 32`) y:
  * Añada `x-edgeoptimize-fetcher-key` con el secreto en sus reglas de enrutamiento junto con los otros encabezados de `x-edgeoptimize-*`.
  * Añada una regla de WAF o administrador de bots para permitir solicitudes en las que `x-edgeoptimize-fetcher-key` coincida con el mismo secreto.
* Optimizar en Edge reenvía este encabezado tal cual: usted es el propietario del ciclo de vida completo de la clave.

## Volver a información general {#return-to-overview}

Para obtener más información sobre Optimizar en Edge, incluidas las oportunidades disponibles, los flujos de trabajo de optimización automática y las preguntas frecuentes, vuelva a [Información general sobre Optimizar en Edge](/help/dashboards/optimize-at-edge/overview.md).
