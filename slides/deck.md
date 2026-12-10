---
marp: true
theme: default
paginate: true
transition: fade
size: 16:9
lang: es
title: "Aspire + Microsoft Foundry: un modelo, un AppHost, cero claves"
description: "Una API mínima de ASP.NET Core que genera una historia con gpt-6-luna en Microsoft Foundry, integrada con Aspire. .NET Conf 2026, Cloud Experts Group."
header: '<img class="event-logo" src="assets/global-ai-lima-logo.png" alt="Global AI Nights Lima">'
footer: "Emiliano Montesdeoca · .NET Conf 2026"
style: |
  @font-face {
    font-family: "Space Grotesk";
    src: url("assets/SpaceGrotesk-VariableFont_wght.ttf") format("truetype");
    font-style: normal;
    font-weight: 300 700;
    font-display: swap;
  }
  :root {
    --lima-navy: #0a2351;
    --lima-midnight: #07142f;
    --lima-blue: #1971bd;
    --lima-sky: #8fc5f1;
    --lima-orange: #f15a24;
    --lima-orange-dark: #a63f16;
    --lima-amber: #ffb31a;
    --lima-ink: #16233c;
    --lima-surface: #f0f5fb;
    --lima-muted: #52627b;
    --lima-border: #d8e1eb;
  }
  section {
    font-family: "Space Grotesk", "Segoe UI", "Inter", system-ui, sans-serif;
    font-size: 30px;
    line-height: 1.36;
    padding: 20px 72px 76px;
    background:
      linear-gradient(90deg, var(--lima-orange) 0 16%, var(--lima-amber) 16% 34%, var(--lima-blue) 34% 74%, var(--lima-navy) 74%) top / 100% 6px no-repeat,
      radial-gradient(ellipse at 96% 6%, rgba(25, 113, 189, 0.08), transparent 25%),
      linear-gradient(180deg, #fffdf9 0%, #ffffff 100%);
    color: var(--lima-ink);
  }
  section h1 { font-size: 1.8em; line-height: 1.12; color: var(--lima-navy); letter-spacing: -0.035em; }
  section.lead h1.cover-title { font-size: 2.5em; line-height: 1.05; }
  section h2 { font-size: 1.42em; line-height: 1.2; color: var(--lima-navy); margin-bottom: 0.6em; }
  section strong { color: var(--lima-navy); }
  section a { color: var(--lima-blue); text-decoration-color: var(--lima-orange); text-underline-offset: 0.1em; }
  section li { margin: 0.4em 0; }
  section li::marker { color: var(--lima-orange); }
  section code { font-size: 0.82em; color: #123d6a; background: var(--lima-surface); padding: 0.1em 0.25em; border-radius: 5px; }
  section pre { font-size: 0.75em; line-height: 1.4; background: var(--lima-surface); border-left: 5px solid var(--lima-orange); border-radius: 0 8px 8px 0; padding: 0.65em 0.85em; }
  section pre code { font-size: 1em; background: transparent; padding: 0; }
  section header { top: 18px; right: 56px; left: auto; width: 92px; text-align: right; }
  section header .event-logo {
    display: block;
    width: 82px;
    height: 82px;
    margin-left: auto;
    object-fit: contain;
    background: #fff;
    border: 1px solid rgba(10, 35, 81, 0.08);
    border-radius: 14px;
    box-shadow: 0 6px 18px rgba(10, 35, 81, 0.12);
  }
  section.lead header { top: 26px; right: 56px; width: 128px; }
  section.lead header .event-logo { width: 116px; height: 116px; border-radius: 18px; }
  section.bio header .event-logo,
  section.compact-logo header .event-logo { width: 68px; height: 68px; }
  section footer { left: 72px; bottom: 18px; font-size: 14px; color: var(--lima-muted); }
  section::after { right: 72px; bottom: 18px; font-size: 14px; color: var(--lima-blue); font-weight: 600; }
  section.lead {
    background:
      radial-gradient(ellipse at 82% 15%, rgba(25, 113, 189, 0.42), transparent 30%),
      radial-gradient(ellipse at 16% 94%, rgba(241, 90, 36, 0.28), transparent 34%),
      radial-gradient(ellipse at 100% 100%, rgba(255, 179, 26, 0.14), transparent 28%),
      linear-gradient(135deg, var(--lima-midnight) 0%, var(--lima-navy) 100%);
    color: #fff;
  }
  section.lead h1, section.lead strong, section.lead a { color: #fff; }
  section.lead h2 { color: var(--lima-amber); }
  section.lead p { color: #eef5fc; }
  section.lead footer, section.lead::after { color: #c1d9f0; }
  section.lead .event-name {
    margin: 0.55em 0 0.45em;
    color: var(--lima-amber);
    font-size: 0.72em;
    line-height: 1.2;
  }
  section.bio .bio-layout {
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
    align-items: center;
    gap: 1.2em;
  }
  section.bio h2 { margin-top: 0.45em; margin-bottom: 0.25em; }
  section.bio .bio-copy { align-self: start; font-size: 0.82em; line-height: 1.3; }
  section.bio .bio-copy ul { margin: 0.5em 0 0.8em; padding-left: 1.1em; }
  section.bio .bio-copy li { margin: 0.45em 0; line-height: 1.28; }
  section.bio .bio-copy strong { color: var(--lima-blue); }
  section.bio .bio-badges {
    display: flex;
    align-items: center;
    gap: 0.6em;
    margin-top: 0.6em;
  }
  section.bio .bio-badges img {
    display: block;
    width: auto;
    height: 96px;
    object-fit: contain;
  }
  section.bio .bio-badges img.mvp {
    height: 50px;
  }
  section.bio .bio-photo {
    display: block;
    width: 100%;
    height: 420px;
    border: 4px solid #fff;
    border-radius: 16px;
    object-fit: cover;
    object-position: center 32%;
    box-shadow: 0 12px 30px rgba(10, 35, 81, 0.18);
  }
  section.hook {
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
  }
  section.hook h1 {
    max-width: 14em;
    font-size: 2.35em;
    line-height: 1.12;
  }
  section.components .component-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 0.45em;
    margin-top: 0.85em;
  }
  section.components .component-card {
    display: flex;
    min-height: 1.65em;
    align-items: center;
    justify-content: center;
    padding: 0.35em 0.45em;
    border: 1px solid var(--lima-border);
    border-left: 4px solid var(--lima-orange);
    border-radius: 8px;
    background: linear-gradient(135deg, #fff 0%, #fff8ee 100%);
    color: var(--lima-navy);
    font-size: 0.72em;
    font-weight: 600;
    text-align: center;
  }
  section.components .component-card:nth-child(even) { border-left-color: var(--lima-blue); }
  section.components .component-transition {
    margin: 0.65em 0 0;
    color: var(--lima-orange-dark);
    font-size: 1.4em;
    font-weight: 600;
    text-align: center;
  }
  section table { font-size: 0.78em; width: 100%; border-collapse: separate; border-spacing: 0; }
  section th { background: var(--lima-navy); color: #fff; }
  section td { border-bottom: 1px solid var(--lima-border); }
  section blockquote { border-left: 5px solid var(--lima-orange); padding: 0.3em 0.7em; color: #344963; background: #fff7eb; }
  .metric { font-size: 1.5em; font-weight: 700; line-height: 1.2; color: var(--lima-navy); }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 1.6em; }
  .small { font-size: 0.75em; color: var(--lima-muted); }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<h1 class="cover-title">Aspire + Microsoft Foundry</h1>

## Un modelo, un AppHost, cero claves

**Emiliano Montesdeoca del Puerto**
<p class="event-name">.NET Conf 2026: creando la próxima generación de aplicaciones .NET</p>

Cloud Experts Group · 20 de noviembre · 6:00 p. m. PHT

<!--
TIEMPO: 0:00 – 0:20

10 diapositivas: 9 de contenido y una de cierre.
Objetivo: 20 minutos de contenido y 5 de preguntas. La sesión es de 25 minutos con las preguntas
incluidas. Las tres demos son el centro de la charla.

Una frase: una API mínima de ASP.NET Core que pide una historia a gpt-6-luna y la devuelve como JSON;
Foundry y la conexión están descritos en el AppHost de Aspire, sin una sola clave.

Agradecer a Cloud Experts Group por organizar el evento y conectar la charla con el futuro de .NET.
-->

---

<!-- _class: bio -->

## Hola, soy Emi

<div class="bio-layout">
  <div class="bio-copy">
    <ul>
      <li>Nacido en Uruguay, canario de corazón</li>
      <li>Responsable del equipo de soluciones en la nube · Intelequia</li>
      <li>Microsoft MVP en tecnologías para desarrolladores desde 2022</li>
      <li>Bloguero / aspirante a influencer</li>
    </ul>
    <div class="bio-badges">
      <img src="assets/most-active-speaker-2025.svg" alt="Ponente más activo de 2025">
      <img src="assets/most-active-speaker-2024.svg" alt="Ponente más activo de 2024">
      <img src="assets/most-active-speaker-2023.svg" alt="Ponente más activo de 2023">
      <img class="mvp" src="assets/microsoft-mvp.png" alt="Microsoft MVP">
    </div>
  </div>
  <img class="bio-photo" src="https://avatars.githubusercontent.com/u/13499480?v=4" alt="Foto de perfil de Emi">
</div>

<!--
TIEMPO: 0:20 – 0:45

Breve. Lo único que quiero que recuerden: ya no programo cada día; lidero un equipo, y lo que más me
importa es que cualquiera del equipo pueda clonar un repo de IA y ejecutarlo el primer día.
-->

---

<!-- _class: lead hook -->

<h1>¿Qué compone una aplicación?</h1>

<!--
TIEMPO: 0:45 – 0:55

Pregunta al público: "¿Qué compone una aplicación?" Dejar unos segundos para que piensen; todavía
no responder.
-->

---

<!-- _class: components -->

## Una aplicación es más que código
<br>
<div class="component-grid">
  <div class="component-card">Servicios</div>
  <div class="component-card">Claves de API y secretos</div>
  <div class="component-card">Base de datos</div>
  <div class="component-card">Entornos</div>
  <div class="component-card">Desarrollo local</div>
  <div class="component-card">Despliegue</div>
  <div class="component-card">Modelos de IA</div>
  <div class="component-card">Roles y permisos</div>
  <div class="component-card">Configuración</div>
  <div class="component-card">Redes</div>
  <div class="component-card">Observabilidad</div>
  <div class="component-card">CI/CD</div>
</div>
<br>
<p class="component-transition">Solo queremos crear una aplicación. ¿Por qué ya nos encontramos con problemas?</p>

<!--
TIEMPO: 0:55 – 1:10

Dejar que lean las cajas. No todas las aplicaciones necesitan todas estas piezas; por ejemplo, esta
demo no usa base de datos. La idea es que cada equipo acaba configurando y conectando varias cosas
antes de escribir código útil.
-->

---

## El problema

Antes de escribir código útil, toda aplicación de IA necesita la misma preparación:

1. Crear Foundry y desplegar ambos modelos desde el portal.
2. Copiar los endpoints y nombres de despliegue en la configuración; las claves terminan en `appsettings.json`, Slack o el archivo `.env` de alguien.
3. Documentar los pasos para que la siguiente persona pueda repetirlos.

**Funciona una vez, para una persona. El siguiente clon parte de cero.**

<!--
TIEMPO: 1:10 – 2:30

Pregunta al chat: ¿quién ha pegado alguna vez una clave de API en appsettings "solo para probar"?
Esperar dos segundos. Todos.

Esto lo hemos hecho todos. Como responsable de equipo, lo que me preocupa no es el portal: es que los pasos
vivan en la cabeza de una persona, que las claves se muevan por el chat y que el siguiente repita
todo. Aspire deja esa infraestructura descrita en el AppHost.
-->

---

<!-- _class: compact-logo -->

## Qué es Aspire

<div class="cols">
<div>

**Una forma de describir en código tu aplicación y todo lo que la rodea.**

- **AppHost**: un archivo C# con tus proyectos, bases de datos, modelos de IA…
- **`aspire run`**: inicia todos los recursos y los conecta
- **Panel**: recursos, registros y trazas
- **`aspire deploy`**: el mismo modelo, en Azure

</div>
<div>

```csharp
var builder = DistributedApplication
    .CreateBuilder(args);

var db = builder.AddPostgres("pg");

builder.AddDotnetProject("web", "../Web/Web.csproj")
       .WithReference(db)
       .WaitFor(db)
       .WithHttpEndpoint(port: 8080)
       .WithExternalHttpEndpoints();

builder.Build().Run();
```

</div>
</div>

<!--
TIEMPO: 2:30 – 4:00

Para quien no lo conoce: el AppHost es un programa de C#. No es YAML. Cada AddX es un recurso;
AddDotnetProject recibe la ruta al proyecto y evita depender de tipos Projects.* generados.
WithReference es "este proyecto necesita aquello" y Aspire le pasa la conexión como variables de
entorno. WaitFor espera a que la base de datos esté lista. WithHttpEndpoint define explícitamente
el endpoint HTTP y WithExternalHttpEndpoints hace que Aspire muestre la URL del navegador. Hoy en vez
de Postgres pondremos Foundry.
El ejemplo de Postgres es solo para la idea.
-->

---

## Qué ocurre al ejecutar `aspire run`

1. Lee el AppHost: **qué** existe y **quién necesita qué**
2. Crea los recursos de Azure que aún no existen (solo la primera vez)
3. Te asigna **roles**, no claves, en esos recursos
4. Inicia tus proyectos y les pasa la información de conexión como **variables de entorno**
5. Abre el **panel**: recursos, consola, registros estructurados y trazas

<!--
TIEMPO: 4:00 – 5:00

Punto 2: la primera vez tarda unos minutos porque crea cosas en Azure de verdad. Por eso hoy
lo traigo ya creado. Punto 3 es la clave de la charla: la cuenta de Foundry se crea con la
autenticación local desactivada y Aspire asigna los roles. No existe ninguna clave que filtrar.
-->

---

<!-- _class: lead hook -->

<h1>¡Hora de la demo!</h1>

<!--
TIEMPO: 5:00 – 19:25

DEMO 1 · Ejecución local (`aspire run`) · 5:00–12:25
Antes de empezar: Foundry y el despliegue story YA creados (aspire run de la mañana), az login
hecho.
Guion:
- Panel → Recursos. Señalar foundry y story (en Azure), y web (en mi máquina).
- web → Environment. Buscar "KEY": no hay. Solo URI y nombres de despliegue.
- Abrir `src/Web/Web.http` y enviar POST `/api/stories` con la idea del faro.
- Mostrar el JSON con el texto devuelto por gpt-6-luna.
Si falla: un intento de un minuto, luego vídeo de respaldo.

DEMO 2 · Observabilidad · 12:25–13:55
Abrir la traza del POST. Enseñar el span de chat de gpt-6-luna. Esto sale de ServiceDefaults y del
switch de telemetría del SDK de OpenAI; no he escrito nada de telemetría a mano.

DEMO 3 · Ahora en Azure (`aspire deploy`) · 13:55–19:25
NO desplegar en directo desde cero: tarda varios minutos. Plan: lanzar `aspire deploy` y enseñar
la salida mientras habla, o enseñar el despliegue de la mañana (consola + URL pública).
Pedir otra historia en la URL pública. Punto clave: el mismo código, ninguna clave; ahora la
identidad es la de la app en Azure.
Si falla: vídeo de respaldo del deploy.
-->

---

## Resumen

- **AppHost:** `AddFoundry`, `AddDeployment`, `AddDotnetProject` y `WithReference`.
- **Web:** API mínima, `DefaultAzureCredential`; sin claves.
- **Ejecución local:** `aspire run`.
- **Despliegue en Azure:** `aspire deploy`.

**Repositorio:** [aspire-foundry-global-ai-lima-2026](https://github.com/emimontesdeoca/aspire-foundry-global-ai-lima-2026)

<!--
TIEMPO: 19:25 – 20:00

La slide para la foto. Terminar el contenido en el minuto 20 y pasar a preguntas.
-->

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Gracias

## ¿Preguntas?

**Emiliano Montesdeoca**
linkedin.com/in/emimontesdeoca · @emimontesdeocaa

<!--
TIEMPO: 20:00 – 25:00

Cinco minutos de preguntas. Dejar esta slide puesta.

Preguntas previsibles:
- ¿Necesito Visual Studio? No: .NET 10 SDK + CLI de Aspire, vale VS Code o la terminal.
- ¿Funciona con Python o TypeScript? Sí: el AppHost puede ser TypeScript y los clientes Python/JS
  leen las mismas variables (STORY_URI, STORY_MODELNAME).
- ¿Y si mi empresa no me deja asignar roles? Tu usuario necesita crear recursos y asignar roles; si
  no, que alguien cree Foundry y lo usas con `AsExisting`.
- ¿Por qué no Aspire.OpenAI? Porque no soporta identidad gestionada; para Foundry en la nube la doc
  de Aspire usa el SDK de OpenAI directamente.
- ¿Cuánto cuesta? El modelo se paga por tokens; Container Apps escala a cero.
  Borra el grupo de recursos al terminar.

Si no sabes una respuesta: "Te responderé por LinkedIn". Y hacerlo.
-->
