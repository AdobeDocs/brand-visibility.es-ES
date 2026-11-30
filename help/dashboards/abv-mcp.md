---
title: MCP de Adobe Brand Visibility
description: Aprenda a utilizar el servidor de Adobe Brand Visibility (ABV) Model Context Protocol (MCP) para acceder a las perspectivas ABV de los asistentes de API externos, CX Enterprise Coworker y Ask ABV.
source-git-commit: 8b191237e7f5be9160457e59c2b612ed98b861f0
workflow-type: tm+mt
source-wordcount: '2226'
ht-degree: 2%
---

# MCP de Adobe Brand Visibility {#abv-mcp}

El servidor de Adobe Brand Visibility (ABV) Model Context Protocol (MCP) incorpora la inteligencia y las capacidades de Adobe Brand Visibility directamente en su asistente de IA preferido.

Con el lenguaje natural, puede:

* Comprenda cómo aparece su marca en las respuestas generadas por IA.
* Analice el rendimiento competitivo e identifique las oportunidades del mercado.
* Comprenda cómo las plataformas de IA representan su marca y qué fuentes influyen en las respuestas generadas por IA.
* Cree y perfeccione su estrategia de monitorización rápida.
* Identifique oportunidades para mejorar la visibilidad de la IA e implementar optimizaciones compatibles.
* Comprenda cómo los bots y agentes de IA acceden a su sitio web y cómo las plataformas de IA generan tráficos de referencia.
* Cargue documentos, PDF e imágenes para proporcionar un contexto adicional para sus preguntas y combinar su propia información con perspectivas de Adobe Brand Visibility.

Las respuestas utilizan datos de Adobe Brand Visibility y, cuando corresponde, incluyen vínculos a vistas relevantes dentro del producto, para que pueda validar los resultados y continuar con el análisis.

>[!NOTE]
>
>El MCP de Adobe Brand Visibility solo está disponible para clientes de ABV de pago.

## Acceder a Adobe Brand Visibility a través de experiencias conversacionales {#conversational-experiences}

Puede interactuar con Adobe Brand Visibility utilizando un lenguaje natural en varias experiencias conversacionales.

### Preguntar a ABV {#ask-abv}

Ask ABV es la experiencia nativa de conversación dentro de Adobe Brand Visibility.

Puede hacer preguntas sobre la visibilidad de la IA de su marca, investigar las tendencias de rendimiento, explorar perspectivas competitivas e identificar oportunidades para mejorar la visibilidad de la IA de su marca sin tener que navegar por paneles individuales.

Ask ABV también le permite subir documentos, PDF e imágenes, para que pueda incorporar su propio contexto empresarial a la conversación y combinarlo con Adobe Brand Visibility Intelligence.

**Introducción**

1. Inicie sesión en Adobe Brand Visibility en [https://abv.adobe.com](https://abv.adobe.com).
1. Abra **Preguntar ABV**.
1. Haga una pregunta sobre la visibilidad de la IA de su marca.
1. Si lo desea, cargue un documento, PDF o imagen para proporcionar un contexto adicional para la pregunta.
1. Haga preguntas de seguimiento para explorar perspectivas y refinar su análisis.

Por ejemplo:

*¿Cómo ha cambiado la cuota de voz de mi marca en las últimas cuatro semanas y qué competidores han ganado visibilidad?*

![Preguntar sobre una conversación ABV que muestre la cuota de voz y la visibilidad de la marca por marca](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### Trabaje con sus propios documentos e imágenes {#work-with-your-own-documents-and-images}

Cargue archivos directamente en una conversación Ask ABV para proporcionar contexto adicional para sus preguntas.

Por ejemplo, puede cargar:

* Estrategias de marketing e informes de campaña.
* Prioridades empresariales y planes de lanzamiento de productos.
* Directrices de marca e información del producto.
* Informes de rendimiento e investigación competitiva.
* Capturas de pantalla de respuestas generadas por IA u otra información relevante.

Ask ABV puede utilizar la información de sus archivos cargados junto con los datos de Adobe Brand Visibility para ayudarle a investigar preguntas comerciales e identificar oportunidades relevantes.

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Brand Visibility se integra de forma nativa con CX Enterprise Coworker, de modo que puede acceder a las perspectivas de Adobe Brand Visibility y a las acciones compatibles directamente desde la experiencia de Coworker.

También puede utilizar Adobe Brand Visibility Intelligence junto con otras funciones de producto de Adobe conectadas para admitir flujos de trabajo entre productos.

Adobe Brand Visibility MCP Server se integra con Coworker Gateway y los manifiestos predeterminados de Coworker lo incluyen. Si su organización está activada y utiliza la configuración predeterminada, no es necesario registrar, conectar o configurar manualmente el servidor ABV MCP.

**Introducción**

1. Abra CX Enterprise Coworker.
1. Iniciar una conversación.
1. Haga una pregunta sobre la visibilidad de la IA de su marca.

Por ejemplo:

*Con Adobe Brand Visibility, permítame ver un resumen ejecutivo del rendimiento de Presencia de marca de mi marca durante las últimas cuatro semanas.*

![Conversación de CX Enterprise Coworker que muestra un resumen de Presencia de marca de Adobe Brand Visibility](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>Las autorizaciones de productos y los permisos de usuario existentes rigen el acceso a las funciones de Adobe Brand Visibility.

### Asistentes de IA externos {#external-ai-assistants}

Puede conectar Adobe Brand Visibility a asistentes de IA externos compatibles a través del servidor MCP de Adobe Brand Visibility.

Esto le permite acceder a las perspectivas de Adobe Brand Visibility y a las acciones compatibles con su asistente de IA preferido, así como combinar Adobe Brand Visibility Intelligence con otras aplicaciones conectadas y fuentes de datos.

Para las implementaciones del asistente de IA empresarial, es posible que un administrador tenga que configurar el conector de forma centralizada antes de que los usuarios individuales puedan conectarse mediante sus cuentas de Adobe.

#### Asistentes de IA compatibles {#compatible-ai-assistants}

Puede conectar el servidor MCP de Adobe Brand Visibility a las siguientes aplicaciones:

* Claude antrópico
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Microsoft 365 Copilot
* GitHub Copilot
* Código Claude
* Cursor
* Códice OpenAI
* CLI de Gemini

También pueden ser compatibles otros asistentes de IA que admiten servidores MCP remotos a través de HTTP transmisible con autenticación OAuth.

Los asistentes de IA externos requieren una conexión inicial y una configuración de autenticación. Las funciones compatibles pueden variar según el asistente de IA, el plan de suscripción y la configuración del administrador.

## Elección de una experiencia de conversación {#choosing-a-conversational-experience}

| | Preguntar a ABV | CX Enterprise Coworker | Asistentes de IA externos |
|---|---|---|---|
| **Dónde se obtiene acceso** | En Adobe Brand Visibility | En CX Enterprise Coworker | Con el asistente de IA que prefiera |
| **Beneficio primario** | Análisis de conversación dentro de ABV | Flujos de trabajo de Adobe entre productos | Inteligencia ABV dentro de sus flujos de trabajo existentes |
| **Configuración obligatoria** | Ninguna | Ninguna para las organizaciones activadas que utilizan configuraciones predeterminadas | Conexión y autenticación iniciales de MCP |
| **Permisos de acceso** | Permisos ABV existentes | Permisos ABV existentes | Permisos ABV existentes y controles específicos del cliente |

## Conecte su asistente de IA {#connect-your-ai-assistant}

En esta sección se describe cómo conectar asistentes de IA externos al servidor MCP de Adobe Brand Visibility.

Si utiliza Preguntar ABV o CX Enterprise Coworker con la configuración predeterminada, no es necesario que siga estas instrucciones de conexión.

### Antes de empezar {#before-you-begin}

Para utilizar el servidor MCP de Adobe Brand Visibility, necesita lo siguiente:

* Acceso a Adobe Brand Visibility ([https://abv.adobe.com](https://abv.adobe.com)) a través de su cuenta de Adobe.
* Acceso a un asistente de IA compatible.
* Permiso para configurar conectores personalizados, si corresponde.

El servidor MCP solo proporciona acceso a organizaciones y marcas a las que ya tiene autorización para acceder en Adobe Brand Visibility.

En los espacios de trabajo empresariales y empresariales, es posible que un administrador tenga que añadir el conector una vez para la organización. A continuación, cada usuario se conecta con su propia cuenta de Adobe.

**Detalles de conexión**

| Configuración | Detalles |
|---|---|
| URL del servidor | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| Nombre de la conexión | Adobe Brand Visibility |
| Tipo de conexión | Servidor MCP remoto |
| Transporte | HTTP reproducible |
| Autenticación | OAuth 2.0 |
| Inicio de sesión | Cuenta de Adobe existente |

Adobe aloja el servidor y lo hace accesible a través de la Internet pública. No es necesario configurar un cortafuegos, una VPN o una lista de permitidos IP.

El servidor admite el registro automático de clientes OAuth. La mayoría de los asistentes de IA no requieren que configure un ID de cliente, un secreto de cliente o una clave de API.

Algunos clientes, como los conectores federados del Copilot de Microsoft 365, requieren una configuración de OAuth adicional.

>[!NOTE]
>
>Las siguientes instrucciones de conexión reflejan la documentación de cada proveedor a partir de octubre de 2026. Los nombres de los menús, los requisitos de suscripción y la funcionalidad admitida pueden cambiar.

### Claude antrópico {#anthropic-claude}

Planes compatibles: Gratis, Pro, Max, Equipo y Empresa. Los planes gratuitos están limitados a un solo conector personalizado.

Una vez configurado el conector, podrá utilizarlo en las aplicaciones móviles [claude.ai](http://claude.ai), Claude Desktop, Cowork y Claude. No puede añadir nuevos conectores desde dispositivos móviles.

#### Planes individuales: Gratis, Pro y Max {#claude-individual-plans}

1. Vaya a **Personalizar** > **Conectores**.
1. Seleccione **+ Agregar**, luego **Agregar conector personalizado**.
1. Escriba `Adobe Brand Visibility` como nombre del conector.
1. Escriba la URL del servidor MCP de Adobe Brand Visibility y seleccione **Continuar**.
1. Revise la configuración de autenticación detectada automáticamente.
1. Seleccione **Continuar**, luego **Agregar**.
1. Seleccione **Conectar** junto a Adobe Brand Visibility.
1. Inicie sesión con su cuenta de Adobe.

#### Planes de equipo y empresa {#claude-team-and-enterprise-plans}

Un propietario de organización o administrador autorizado debe añadir primero el conector.

**Configuración del administrador**

1. Vaya a **Configuración de la organización** > **Conectores**.
1. Seleccione **Agregar** > **Personalizado** > **Web**.
1. Escriba `Adobe Brand Visibility` como nombre del conector.
1. Introduzca la URL del servidor MCP de Adobe Brand Visibility.
1. Revise la configuración de autenticación detectada.
1. En **Autenticación**, seleccione **Iniciar sesión cuando sea necesario** (recomendado) o **Iniciar sesión ahora**.
1. Deje **Encabezados de solicitud** vacíos.
1. Seleccione **Añadir**.

**Configuración de usuario individual**

1. Vaya a **Personalizar** > **Conectores**.
1. Busque Adobe Brand Visibility.
1. Seleccione **Conectar**.
1. Inicie sesión con su cuenta de Adobe.

**Uso de ABV en una conversación**

Seleccione el botón **+** en la entrada del chat, abra **Conectores** y habilite Adobe Brand Visibility.

### OpenAI ChatGPT {#openai-chatgpt}

Planes admitidos: Plus, Pro, Business, Enterprise y Edu, según la guía de configuración de octubre de 2026.

Superficie admitida: ChatGPT en la web.

Las acciones compatibles varían según el plan de suscripción. Es posible que los planes personales solo admitan operaciones de lectura y recuperación, mientras que los planes empresariales, empresariales y editoriales admiten acciones adicionales que dependen de la configuración del administrador.

#### Planes personales: Plus y Pro {#chatgpt-personal-plans}

1. Vaya a **Configuración** > **Aplicaciones** > **Configuración avanzada**.
1. Habilitar **modo de desarrollador**.
1. Vuelva a **Configuración** > **Aplicaciones** y seleccione **Crear**.
1. Introduzca la siguiente configuración:
   * Nombre: `Adobe Brand Visibility`
   * Descripción: `Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * URL del servidor MCP: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * Autenticación: **OAuth**
1. Confirme que confía en la conexión.
1. Seleccione **Crear**.
1. Inicie sesión con su cuenta de Adobe.

#### Espacios de trabajo empresariales {#chatgpt-business-workspaces}

Un administrador o propietario autorizado del área de trabajo debe crear y publicar la conexión.

1. Vaya a **Configuración de Workspace** > **Aplicaciones** > **Crear**.
1. Habilitar **modo de desarrollador** cuando se le solicite.
1. Introduzca el nombre del conector, la descripción, la URL del servidor y la autenticación OAuth.
1. Seleccione **Herramientas de exploración**.
1. Autentique con su cuenta de Adobe.
1. Seleccione **Crear**.
1. Pruebe la conexión de borrador en una nueva conversación.
1. Vaya a **Configuración de Workspace** > **Aplicaciones** > **Borradores** y seleccione **Publicar**.

Los miembros de Workspace pueden localizar Adobe Brand Visibility en su configuración de aplicaciones y conectarse con sus cuentas de Adobe individuales.

#### Espacios de trabajo de Enterprise y Edu {#chatgpt-enterprise-and-edu-workspaces}

1. Un administrador habilita **Modo de desarrollador** en **Configuración de Workspace** > **Permisos y funciones** > **Datos conectados**.
1. Los usuarios autorizados habilitan el **modo de desarrollador** en su configuración personal.
1. Cree la conexión con la misma configuración que los espacios de trabajo empresariales.
1. Un administrador publica la conexión desde **configuración de Workspace** > **Aplicaciones** > **Borradores**.
1. Configure las acciones permitidas y el acceso de los usuarios según corresponda.

>[!NOTE]
>
>Cuando hay nuevas funciones de MCP de Adobe Brand Visibility disponibles, es posible que **los administradores** tengan que actualizar la conexión publicada en **Configuración de Workspace** > **Aplicaciones** > **Control de acciones** > **Actualizar**. Las acciones descubiertas recientemente pueden requerir una habilitación explícita.

**Usar Adobe Brand Visibility en una conversación**

Inicie una nueva conversación y seleccione Adobe Brand Visibility en el menú de herramientas o mencione Adobe Brand Visibility directamente en el mensaje.

Para preguntas de seguimiento que requieran datos ABV adicionales, seleccione o vuelva a mencionar el conector cuando sea necesario.

### Microsoft Copilot Studio {#microsoft-copilot-studio}

Microsoft Copilot Studio permite crear agentes personalizados que utilizan datos de Adobe Brand Visibility y acciones compatibles. Puede publicar estos agentes en canales como Microsoft Teams y Microsoft 365 Copilot.

**Requisitos previos**

* Acceso a Microsoft Copilot Studio.
* Permiso para editar un agente.
* Políticas de datos de Power Platform que permiten la conexión.

**Configuración**

1. Abra el agente y vaya a **Herramientas**.
1. Seleccione **Agregar una herramienta** > **Nueva herramienta** > **Protocolo de contexto de modelo**.
1. Escriba lo siguiente:
   * Nombre del servidor: `Adobe Brand Visibility`
   * Descripción del servidor: `Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * URL del servidor: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. Seleccione **OAuth 2.0** como método de autenticación.
1. Seleccione **Detección dinámica**.
1. Seleccione **Crear** y después **Siguiente**.
1. Seleccione **Crear una nueva conexión**.
1. Inicie sesión con su cuenta de Adobe.
1. Seleccione **Agregar al agente**.
1. Pruebe el agente y publíquelo en los canales seleccionados.

Los administradores pueden desactivar las funciones que modifican los datos si se requiere un agente de solo lectura.

### Microsoft 365 Copilot {#microsoft-365-copilot}

Los administradores de Microsoft 365 pueden hacer que Adobe Brand Visibility esté disponible mediante un conector federado personalizado. Los conectores federados están diseñados para el acceso de solo lectura. Si necesita acciones de escritura, considere Microsoft Copilot Studio en su lugar.

**Requisitos previos**

* Permisos de administrador global o administrador de IA.
* Licencias Copilot para Microsoft 365.
* Acceso al portal para desarrolladores de Teams.
* Detalles de configuración de OAuth de Adobe.

>[!NOTE]
>
>Póngase en contacto con su ingeniero de éxito del cliente de Adobe antes de configurar esta conexión.

**Configuración**

1. Abra el portal para desarrolladores de Teams.
1. Vaya a **Herramientas** > **Registro de cliente de OAuth** > **Nueva conexión de OAuth**.
1. Introduzca la configuración de OAuth proporcionada por Adobe.
1. Guarde la configuración y copie el ID de registro del cliente de OAuth.
1. En el centro de administración de Microsoft 365, vaya a **Copilot** > **Conectores** > **Galería**.
1. Seleccione **Crear un nuevo conector**.
1. Seleccione **Conectarse al servidor MCP**.
1. Escriba `Adobe Brand Visibility` como nombre para mostrar y la URL del servidor ABV MCP como URL base.
1. Introduzca el ID de registro de OAuth y guarde los cambios.
1. Use **Despliegue por fases** para probar la conexión antes de implementarla para todos los usuarios.

### Copiloto de GitHub en código de Visual Studio {#github-copilot-vscode}

**Requisitos previos:** Una versión reciente de código de Visual Studio con Copiloto de GitHub autenticado.

1. Abra la Paleta de comandos.
1. Ejecutar **MCP: Agregar servidor**.
1. Seleccione **HTTP**.
1. Introduzca la URL del servidor ABV MCP.
1. Escriba `adobe-brand-visibility` como nombre de servidor.
1. Seleccione la configuración **Global** o **Workspace**.
1. Confíe e inicie el servidor cuando se le solicite.
1. Inicie sesión con su cuenta de Adobe.
1. Abra Copilot Chat en modo Agente y compruebe que Adobe Brand Visibility aparece en la lista de herramientas.

También puede agregar la siguiente configuración al archivo `.vscode/mcp.json` de su área de trabajo:

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Aplicación GitHub Copilot {#github-copilot-app}

1. Vaya a **Personalizar** > **MCP** > **Agregar servidor personalizado**.
1. Seleccione **HTTPS**.
1. Escriba `Adobe Brand Visibility` como título.
1. Introduzca la URL del servidor MCP de Adobe Brand Visibility.
1. Seleccione **Guardar**.
1. Inicie sesión con su cuenta de Adobe cuando se le solicite.

Para usar el conector en una conversación, escribe `/` y selecciona **Adobe Brand Visibility**.

### Código Claude {#claude-code}

Ejecute el siguiente comando en el terminal:

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Agregue `--scope user` para que la conexión esté disponible en todos los proyectos.

Inicie el código de Claude, ingrese `/mcp`, seleccione `adobe-brand-visibility` y elija **Autenticar** para iniciar sesión con su cuenta de Adobe.

### Cursor {#cursor}

Vaya a **Configuración del cursor** > **MCP** > **Agregar nuevo servidor MCP**.

Alternativamente, agregue la siguiente configuración a `~/.cursor/mcp.json` para todos los proyectos o a `.cursor/mcp.json` para un proyecto específico:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

Seleccione **Connect** o **Needs login** junto al servidor y realice la autenticación con su cuenta de Adobe.

### Códice OpenAI {#openai-codex}

Ejecute los siguientes comandos:

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

Como alternativa, en la aplicación de escritorio Codex, vaya a **Configuración** > **Servidores MCP** > **Agregar servidor**, seleccione **HTTP transmisible** e introduzca la URL del servidor ABV MCP.

### CLI de Gemini {#gemini-cli}

Ejecute el siguiente comando:

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Inicie Gemini CLI y ejecute lo siguiente:

```
/mcp auth adobe-brand-visibility
```

Autentique usando su cuenta de Adobe y use `/mcp` para verificar la conexión.

También puede configurar el servidor en `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Otros asistentes de IA compatibles con MCP {#other-mcp-compatible-ai-assistants}

Para conectarse, haga lo siguiente:

1. Busque la opción para agregar un conector personalizado, un servidor MCP o una herramienta.
1. Introduzca la URL del servidor MCP de Adobe Brand Visibility.
1. Seleccione Autenticación OAuth o utilice la configuración detectada automáticamente.
1. Inicie sesión con su cuenta de Adobe.

Los asistentes de IA que solo admiten servidores MCP instalados localmente no pueden conectarse directamente al servidor MCP de Adobe Brand Visibility.

### Compruebe la conexión {#verify-your-connection}

Después de conectar Adobe Brand Visibility a su asistente de IA, inicie una conversación con el conector habilitado y pregunte:

*Con Adobe Brand Visibility, ¿a qué organizaciones y marcas tengo acceso?*

El ayudante debe devolver las organizaciones y marcas a las que está autorizado a acceder.
