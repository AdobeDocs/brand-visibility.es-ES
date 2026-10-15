---
title: Recuperación de las claves de API
description: Recuperación de las claves de la API de Edge Optimize de producción y ensayo desde Adobe Brand Visibility.
feature: Opportunities
autotag-review: '2026-07-15T18:05:12.505Z'
TQID: 'https://experienceleague.adobe.com/X3vIzxrlaqJ5Mx3K8rOpX2QqgGyxT6p8qfdLzTWC1gQ'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5fccad27de627c8685a0cfe51de3ce78205ab8e2
workflow-type: tm+mt
source-wordcount: '332'
ht-degree: 100%
---

# Recuperación de las claves de API

Antes de configurar la CDN, recupere las claves de API de Edge Optimize de la IU de Adobe Brand Visibility. Necesita una clave de API de **producción** para el tráfico en directo. De forma opcional, también puede recuperar una clave de API de **ensayo** para probar primero el enrutamiento en un nombre de host de ensayo.

## Clave de API de producción

1. Vaya a **Administración de marcas** y haga clic en la etiqueta **CDN**.

   ![Administración de marcas: reenvío de registros de CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

2. Localice la sección **Implementar optimizaciones en agentes de IA**. Haga clic en el botón **Habilitar**.

   ![Implementar optimizaciones en agentes de IA: pendiente](/help/assets/optimize-at-edge/cs-fastly-enable-button.png)

3. En el cuadro de diálogo de confirmación, seleccione **Habilitar**.

   ![Cuadro de diálogo de confirmación del motor de optimización Habilitar](/help/assets/optimize-at-edge/byocdn-enable-optimization-engine-dialog.png)

4. Seleccione **Ver detalles**. En el cuadro de diálogo **Implementar detalles de optimizaciones**, copie la **clave de API de producción** (use **Copiar** junto al campo).

   ![Clave de API de producción en Implementar detalles de optimizaciones](/help/assets/optimize-at-edge/byocdn-production-api-key-details.png)

   >[!NOTE]
   >El cuadro de diálogo puede mostrar que la configuración no se ha completado. Esto es lo previsto hasta que se verifique el enrutamiento: puede seguir copiando la clave de API para que su equipo de TI o CDN pueda finalizar la configuración.

Además, si necesita ayuda con los pasos anteriores, póngase en contacto con el equipo de cuentas de Adobe o con `abv-at-edge@adobe.com`.

## Clave de API de ensayo (opcional)

Para validar el enrutamiento en un entorno inferior antes de habilitar el enrutamiento de producción, puede configurar un nombre de host de ensayo.

**Requisitos**

* El nombre de host de ensayo debe estar en el **mismo dominio registrable** que el de producción (por ejemplo, `https://staging.example.com` cuando la producción es `https://www.example.com`).
* Solo **un** dominio de ensayo por sitio. Una vez guardado, no se puede cambiar sin ponerse en contacto con Adobe.

**Pasos**

1. Vaya a **Administración de marcas** y haga clic en la etiqueta **CDN**.
2. En **Implementar optimizaciones en agentes de IA**, seleccione **Añadir dominio de ensayo** (o **Dominio de ensayo** si ya se ha configurado uno).
3. Escriba la dirección URL de ensayo completa (incluido `https://`) y seleccione **Establecer dominio**.
4. Copie la clave de la API de **ensayo** del cuadro de diálogo de confirmación.

   ![Clave de API del dominio de ensayo](/help/assets/optimize-at-edge/byocdn-staging-domain-api-key.png)

Implemente las mismas reglas de enrutamiento en el entorno de ensayo mediante la clave de API de ensayo.

Si necesita ayuda, póngase en contacto con `abv-at-edge@adobe.com`.

## Pasos siguientes

Después de recuperar las claves de API, vuelva a la [guía de configuración de la CDN](/help/dashboards/optimize-at-edge/overview.md#cdn-configuration-guides) para configurar el enrutamiento.
