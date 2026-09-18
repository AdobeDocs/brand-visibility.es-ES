<?xml version="1.0" encoding="UTF-8"?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" xmlns:okp="okapi-framework:xliff-extensions" xmlns:its="http://www.w3.org/2005/11/its" xmlns:itsxlf="http://www.w3.org/ns/its-xliff/" version="1.2" its:version="2.0">
<file original="help/dashboards/optimize-at-edge/apache-http-server.md.mdsc" source-language="en-US" target-language="en-XX" datatype="x-text/markdown">
<body>
<trans-unit id="tu15" xml:space="preserve">
<source xml:lang="en-US">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</source>
<target xml:lang="en-XX">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</target>
</trans-unit>
<trans-unit id="tu1" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Optimize at Edge - Apache HTTP Server</source>
<target xml:lang="en-XX">Optimizar en Edge: servidor HTTP de Apache</target>
</trans-unit>
<trans-unit id="tu2" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Learn how to configure Apache HTTP Server (self-hosted reverse proxy) BYOCDN for Optimize at Edge in Adobe Brand Visibility.</source>
<target xml:lang="en-XX">Obtenga información sobre cómo configurar el servidor HTTP de Apache (proxy inverso autoalojado) BYOCDN para Optimizar en Edge en Adobe Brand Visibility.</target>
</trans-unit>
<trans-unit id="tu3" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server</source>
<target xml:lang="en-XX">Servidor HTTP Apache</target>
</trans-unit>
<trans-unit id="tu4" xml:space="preserve">
<source xml:lang="en-US">This configuration applies when Apache HTTP Server acts as the reverse proxy in front of your origin (a self-hosted setup, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>without<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). It routes agentic traffic (requests from AI bots and LLM user agents) to the Edge Optimize backend service (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Human visitors and SEO bots continue to be served from your origin as usual. To test the configuration, after the setup is complete, look for the header <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> in the response.</source>
<target xml:lang="en-XX">Esta configuración se aplica cuando el servidor HTTP Apache actúa como proxy inverso delante de su origen (una configuración autoalojada, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>sin<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). Enruta el tráfico agéntico (solicitudes de bots de IA y agentes de usuario LLM) al servicio de back-end de Edge Optimize (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Los visitantes humanos y los bots de SEO se siguen sirviendo desde su origen como de costumbre. Para probar la configuración, una vez completados los ajustes, busque el encabezado <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> en la respuesta.</target>
</trans-unit>
<trans-unit id="tu5" xml:space="preserve">
<source xml:lang="en-US">The integration is a set of native Apache <ph id="1" ctype="x-CODE">`Include`</ph> files — there is no code or worker to deploy. You download three files, set your API key, and add two <ph id="2" ctype="x-CODE">`Include`</ph> lines to your virtual host.</source>
<target xml:lang="en-XX">La integración es un conjunto de archivos Apache <ph id="1" ctype="x-CODE">`Include`</ph> nativos; no hay código ni trabajador que implementar. Descarga tres archivos, establece su clave de API y añade dos líneas de <ph id="2" ctype="x-CODE">`Include`</ph> a su host virtual.</target>
</trans-unit>
<trans-unit id="tu6" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisites<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Requisitos previos<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu7" xml:space="preserve">
<source xml:lang="en-US">Before you set up the Apache routing rules, ensure you have:</source>
<target xml:lang="en-XX">Antes de configurar las reglas de enrutamiento de Apache, asegúrese de lo siguiente:</target>
</trans-unit>
<trans-unit id="tu8" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server 2.4 or later with these modules enabled: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph>, and <ph id="7" ctype="x-CODE">`setenvif`</ph>.</source>
<target xml:lang="en-XX">Servidor HTTP Apache 2.4 o posterior con estos módulos habilitados: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph> y <ph id="7" ctype="x-CODE">`setenvif`</ph>.</target>
</trans-unit>
<trans-unit id="tu9" xml:space="preserve">
<source xml:lang="en-US">Access to your Apache configuration (the <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> for your site) and the ability to reload Apache.</source>
<target xml:lang="en-XX">Acceda a la configuración de Apache (el <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> para su sitio) y la capacidad de volver a cargar Apache.</target>
</trans-unit>
<trans-unit id="tu10" xml:space="preserve">
<source xml:lang="en-US">An Edge Optimize API key retrieved from the Adobe Brand Visibility UI. For steps, see <ph id="1" ctype="x-LINK">[</ph>Retrieve your API keys<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</source>
<target xml:lang="en-XX">Haber recuperado una clave de API de Edge Optimize de la IU de Adobe Brand Visibility. Para ver los pasos, consulte <ph id="1" ctype="x-LINK">[</ph>Recuperar las claves de API<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</target>
</trans-unit>
<trans-unit id="tu11" xml:space="preserve">
<source xml:lang="en-US">(Optional) To test staging routing, see <ph id="1" ctype="x-LINK">[</ph>Staging API key<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</source>
<target xml:lang="en-XX">(Opcional) Para probar el enrutamiento de ensayo, consulte <ph id="1" ctype="x-LINK">[</ph>Clave de API de ensayo<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</target>
</trans-unit>
<trans-unit id="tu12" xml:space="preserve">
<source xml:lang="en-US">Configuration</source>
<target xml:lang="en-XX">Configuración</target>
</trans-unit>
<trans-unit id="tu13" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Download the configuration files<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Descargue los archivos de configuración<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu14" xml:space="preserve">
<source xml:lang="en-US">Download the three Edge Optimize include files from the <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimize at Edge code samples repository<ph id="2" ctype="x-LINK">[#$tu15]</ph> and place them in a directory on your Apache server (for example, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</source>
<target xml:lang="en-XX">Descargue los tres archivos de inclusión de Edge Optimize del repositorio de muestras de código de <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimizar en Edge<ph id="2" ctype="x-LINK">[#$tu15]</ph> y colóquelos en un directorio de su servidor Apache (por ejemplo, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</target>
</trans-unit>
<trans-unit id="tu16" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">File</source>
<target xml:lang="en-XX">Archivo</target>
</trans-unit>
<trans-unit id="tu17" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Purpose</source>
<target xml:lang="en-XX">Función</target>
</trans-unit>
<trans-unit id="tu18" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></target>
</trans-unit>
<trans-unit id="tu19" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Detects AI bots, injects the Edge Optimize headers, routes HTML page requests to the backend, and sets up cache isolation and failover.</source>
<target xml:lang="en-XX">Detecta bots de IA, inserta encabezados de Edge Optimize, enruta las solicitudes de página de HTML al backend y configura el aislamiento de caché y la conmutación por error.</target>
</trans-unit>
<trans-unit id="tu20" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></target>
</trans-unit>
<trans-unit id="tu21" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Replays the original request against your origin if Edge Optimize returns an error.</source>
<target xml:lang="en-XX">Reproduce la solicitud original con el origen si Edge Optimize devuelve un error.</target>
</trans-unit>
<trans-unit id="tu22" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`domains.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph></target>
</trans-unit>
<trans-unit id="tu23" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Enables Optimize at Edge per domain and holds your API key.</source>
<target xml:lang="en-XX">Habilita Optimizar en Edge por dominio y contiene su clave de API.</target>
</trans-unit>
<trans-unit id="tu24" xml:space="preserve">
<source xml:lang="en-US">You do not need to modify <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> or <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use them as-is.</source>
<target xml:lang="en-XX">No necesita modificar <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> o <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph>; utilícelos tal cual.</target>
</trans-unit>
<trans-unit id="tu25" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Enable your domain and set the API key (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Habilite su dominio y establezca la clave de API (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu26" xml:space="preserve">
<source xml:lang="en-US">Edit <ph id="1" ctype="x-CODE">`domains.conf`</ph> and add one line per domain you are enabling. Replace the host with your domain and <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> with the key from the Adobe Brand Visibility UI. Domains not listed route to origin unchanged, so you can enable one domain at a time.</source>
<target xml:lang="en-XX">Edite <ph id="1" ctype="x-CODE">`domains.conf`</ph> y añada una línea por cada dominio que habilite. Reemplace el host por su dominio y <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> por la clave de la IU de Adobe Brand Visibility. Los dominios no enumerados se dirigen al origen sin cambios, por lo que puede habilitar un dominio a la vez.</target>
</trans-unit>
<trans-unit id="tu27" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Include the files in your virtual host<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Incluya los archivos en el host virtual<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu28" xml:space="preserve">
<source xml:lang="en-US">Add the two <ph id="1" ctype="x-CODE">`Include`</ph> lines to your existing <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph>. The routing file goes <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>before<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> your rewrite and <ph id="5" ctype="x-CODE">`ProxyPass`</ph> rules; the failover file goes <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>after<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> them. In the example below, lines marked <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> are the only lines you add for Optimize at Edge — everything else (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph>, and the rest) is your existing, unchanged configuration.</source>
<target xml:lang="en-XX">Incluya las dos líneas de <ph id="1" ctype="x-CODE">`Include`</ph> a su <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph> existente. El archivo de enrutamiento va <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>antes<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> de la reescritura y las reglas de <ph id="5" ctype="x-CODE">`ProxyPass`</ph>; el archivo de conmutación por error va <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>después<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> de ellas. En el ejemplo siguiente, las líneas marcadas como <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> son las únicas que incluye para Optimizar en Edge; todo lo demás (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph> y el resto) es la configuración existente sin modificar.</target>
</trans-unit>
<trans-unit id="tu29" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Reload Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Vuelva a cargar Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu30" xml:space="preserve">
<source xml:lang="en-US">Validate the configuration and reload Apache to apply the changes.</source>
<target xml:lang="en-XX">Valide la configuración y vuelva a cargar Apache para aplicar los cambios.</target>
</trans-unit>
<trans-unit id="tu31" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></target>
</trans-unit>
<trans-unit id="tu32" xml:space="preserve">
<source xml:lang="en-US">Bot-optimized and human responses are kept in separate cache entries automatically (the routing file sets <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). If your Apache already uses <ph id="2" ctype="x-CODE">`mod_cache`</ph>, ensure it has <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> so the cache lookup runs after the Edge Optimize headers are set.</source>
<target xml:lang="en-XX">Las respuestas humanas y optimizadas para bots se guardan automáticamente en entradas de caché independientes (el archivo de enrutamiento establece <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). Si su Apache ya utiliza <ph id="2" ctype="x-CODE">`mod_cache`</ph>, asegúrese de que tenga <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> para que la búsqueda en la caché se ejecute después de establecer los encabezados de Edge Optimize.</target>
</trans-unit>
<trans-unit id="tu33" xml:space="preserve">
<source xml:lang="en-US">Allow Optimize at Edge through firewall rules (optional)</source>
<target xml:lang="en-XX">Permitir Optimizar en Edge mediante reglas de cortafuegos (opcional)</target>
</trans-unit>
<trans-unit id="tu34" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></target>
</trans-unit>
<trans-unit id="tu35" xml:space="preserve">
<source xml:lang="en-US">Verify the setup</source>
<target xml:lang="en-XX">Verificación de la configuración</target>
</trans-unit>
<trans-unit id="tu36" xml:space="preserve">
<source xml:lang="en-US">After completing the setup, verify that bot traffic is being routed to Edge Optimize and that human traffic remains unaffected.</source>
<target xml:lang="en-XX">Una vez completada la configuración, compruebe que el tráfico de bots se enrute a Edge Optimize y que el tráfico humano no se vea afectado.</target>
</trans-unit>
<trans-unit id="tu37" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test bot traffic (should be optimized)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Probar el tráfico de bots (debe optimizarse)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu38" xml:space="preserve">
<source xml:lang="en-US">Simulate an AI bot request using an agentic user-agent:</source>
<target xml:lang="en-XX">Simule una solicitud de bot de IA con un agente de usuario agéntico:</target>
</trans-unit>
<trans-unit id="tu39" xml:space="preserve">
<source xml:lang="en-US">A successful response includes the <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header, confirming that the request was routed through Edge Optimize:</source>
<target xml:lang="en-XX">Una respuesta correcta incluye el encabezado <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>, que confirma que la solicitud se enrutó mediante Edge Optimize:</target>
</trans-unit>
<trans-unit id="tu40" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test human traffic (should NOT be affected)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Probar el tráfico humano (NO debería verse afectado)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu41" xml:space="preserve">
<source xml:lang="en-US">Simulate a regular human browser request:</source>
<target xml:lang="en-XX">Simule una solicitud normal de un explorador:</target>
</trans-unit>
<trans-unit id="tu42" xml:space="preserve">
<source xml:lang="en-US">The response should <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>not<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contain the <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header. The page content and response time should remain identical to before enabling Optimize at Edge.</source>
<target xml:lang="en-XX">La respuesta <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>no<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> debe contener el encabezado <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>. El contenido de la página y el tiempo de respuesta deben ser idénticos al de antes de habilitar Optimizar en Edge.</target>
</trans-unit>
<trans-unit id="tu43" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. How to differentiate between the two scenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Cómo diferenciar entre dos escenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu44" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Header</source>
<target xml:lang="en-XX">Encabezado</target>
</trans-unit>
<trans-unit id="tu45" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Bot traffic (optimized)</source>
<target xml:lang="en-XX">Tráfico de bots (optimizado)</target>
</trans-unit>
<trans-unit id="tu46" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Human traffic (unaffected)</source>
<target xml:lang="en-XX">Tráfico humano (no afectado)</target>
</trans-unit>
<trans-unit id="tu47" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></target>
</trans-unit>
<trans-unit id="tu48" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present — contains a unique request ID</source>
<target xml:lang="en-XX">Presente: contiene un ID de solicitud único</target>
</trans-unit>
<trans-unit id="tu49" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Ausente</target>
</trans-unit>
<trans-unit id="tu50" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></target>
</trans-unit>
<trans-unit id="tu51" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present only if failover occurred (value: <ph id="1" ctype="x-CODE">`1`</ph>)</source>
<target xml:lang="en-XX">Solo está presente si se produjo la conmutación por error (valor: <ph id="1" ctype="x-CODE">`1`</ph>)</target>
</trans-unit>
<trans-unit id="tu52" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Ausente</target>
</trans-unit>
<trans-unit id="tu53" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></target>
</trans-unit>
<trans-unit id="tu54" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></target>
</trans-unit>
</body>
</file>
</xliff>