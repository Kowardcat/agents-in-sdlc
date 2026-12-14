---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como desarrollador, el flujo de trabajo suele consistir en localizar todos los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se ha omitido y volver a realizar una modificación... La lista continúa.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma similar a un desarrollador: empieza explorando la estructura existente del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores que encuentre. Vamos a explorar cómo puedes usar el modo agente para incorporar nueva funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza las tareas en el IDE, lo que permite ciclos de respuesta rápidos e interacción. El agente en la nube está diseñado como compañero de programación: trabaja de forma asincrónica como un miembro del equipo e interactúa contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por el modo agente de Copilot antes de fusionarlos en el código base.

## Escenario

A medida que crece la lista de juegos, quieres permitir que los usuarios filtren por categoría y editorial. Ya has añadido una función auxiliar de editoriales en el ejercicio anterior y ahora completarás el trabajo restante en la capa de datos, la interfaz y las pruebas con el modo agente de Copilot.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, vamos a explorar el sitio web de Tailspin Toys para comprender su funcionalidad actual.

El sitio web es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite a los usuarios publicar juegos y mostrar información sobre ellos. El sitio es una única aplicación de Astro que renderiza sus páginas como HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM: no hay una API de backend separada ni un framework de interfaz del lado del cliente. Las funciones auxiliares reutilizables de acceso a datos están en `src/lib/` y cualquier interactividad se añade con un pequeño `<script>` de alcance limitado en Astro mediante API estándar del DOM.

### Iniciar el sitio web

Para facilitar la ejecución del sitio web, se ha proporcionado la tarea `npm run dev`, que inicia el único servidor de desarrollo de Astro. Puedes ejecutarla en tu GitHub Codespace siguiendo estos pasos:

1. Vuelve a tu codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una nueva ventana de terminal dentro de tu Codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva y cámbiate a ella para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, deberías ver un banner que indica la URL, similar al siguiente:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo que te pide abrir una ventana del navegador en `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio web manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor de Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> Cuando utilizas un codespace, al seleccionar un enlace a la URL de localhost desde el terminal del codespace se abrirá automáticamente `https://<your-codespace-name>-4321.app.github.dev/`. Se trata de un túnel privado hacia el codespace que aloja el servidor web.

### Explorar el sitio web

Cuando el sitio esté en ejecución, puedes explorar su funcionalidad. Las funciones principales incluyen:

- **Home Page**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Game Details Page**: al seleccionar un juego, accederás a una página de detalles con más información sobre el juego, incluida su descripción, editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar entre ejercicios; cada paso lo indicará cuando sea necesario.
La implementación inicial del sitio es funcional, pero queremos mejorarla añadiendo nuevas capacidades. Empecemos por revisar el backlog. Cuando creaste el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias: pide a GitHub Copilot que te muestre esos elementos.

1. Selecciona **Agent** en el selector de agentes de la vista de Chat. El agente **Agent** planifica e implementa cambios de forma autónoma en varios archivos, ejecuta comandos de terminal e invoca herramientas.

   ![Captura de pantalla que muestra el selector de modo agente en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Las personas que han creado este taller no indican ninguna preferencia por un modelo concreto. Para crear el taller usamos Claude Sonnet 4.5 y por eso lo incluimos en las instrucciones. Esperamos que las sugerencias de código sean relativamente coherentes para garantizar una buena experiencia. Sin embargo, como los modelos de IA son probabilistas, es posible que las sugerencias recibidas difieran de las indicadas en el taller. Esto es completamente normal y esperado.

> [!NOTE]
> Debido a la naturaleza probabilista de los modelos de IA, Copilot puede utilizar un comando MCP distinto, pero debería poder completar la tarea de todos modos.

3. Pregunta a Copilot por el backlog de incidencias enviando el siguiente aviso:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando y enumerar todas las incidencias.
5. Revisa la lista generada.

Observa cómo Copilot ha priorizado los elementos según los que considera más útiles para la persona usuaria.

## Revisar los archivos de instrucciones

Antes de iniciar al agente para generar el código, conviene revisar el archivo de instrucciones que usarás para proporcionar contexto a Copilot. Aprovecharás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contiene contexto sobre cómo incorporar funcionalidad al sitio.

1. En tu codespace, navega hasta `.github/instructions/ui.instructions.md`.
2. Observa la orientación general sobre cómo incorporar funcionalidades. Esto incluye:
   - Una descripción de la arquitectura.
   - Principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - Enlaces a archivos de instrucciones específicos para distintos tipos de archivo, incluidos:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizar contenido, dividir instrucciones complejas en partes más manejables y proporcionar ejemplos y plantillas.

## Implementar la funcionalidad de filtrado

Para completar el filtrado, será necesario realizar al menos tres actualizaciones distintas en la aplicación:

- Añadir o mejorar la lógica de filtrado restante en la capa de datos (`src/lib/`);
- Añadir o actualizar las pruebas del comportamiento de filtrado;
- Actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y superar todas las comprobaciones antes de fusionar el trabajo en el código base. ¡El modo agente de Copilot puede realizar estas tareas por ti! Vamos a añadir la funcionalidad.

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Captura de pantalla que muestra un ejemplo de selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Asegúrate de que **Agent** siga seleccionado en el selector de agentes de la vista de Chat.

   ![Captura de pantalla que muestra el selector de modo agente en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Asegúrate de que **Claude Sonnet 4.5** siga seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad basándose en la incidencia relacionada del backlog utilizando el siguiente aviso:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza explorando el proyecto y localizando los archivos asociados a la funcionalidad deseada. Verás que encuentra tanto las funciones auxiliares de la capa de datos como la interfaz y las pruebas. Después empieza a modificar los archivos y ejecutar las pruebas.

   ![Captura de pantalla que muestra a Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Verás que Copilot realiza varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos según la complejidad de la tarea y del código base. Durante ese proceso, es posible que aparezcan los botones **Keep** y **Undo** en el editor de código. Cuando Copilot termine, tendrás un botón **Keep** o **Undo** para todos los cambios, así que no tienes que seleccionarlos mientras el trabajo está en curso.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura de pantalla que muestra un diálogo en el panel de Copilot Chat que pregunta si se desea ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas e incluso algunas pruebas podrían fallar durante el proceso. ¡No pasa nada! Copilot alterna entre la generación de código y las pruebas hasta completar la tarea y no detectar errores.

   ![Captura de pantalla que muestra una sesión de chat completa con el modo agente de Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examina el código generado para detectar posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o por cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio web en ejecución. ¡Explora la nueva funcionalidad!
11. Cuando hayas confirmado que todo funciona y hayas revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio has explorado cómo usar el modo agente de GitHub Copilot para añadir nuevas capacidades al sitio web de Tailspin Toys. Hemos aprendido cómo:

- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- revisar los cambios y las pruebas generados por el modo agente de Copilot antes de fusionarlos en el código base.

Ahora, [prueba la función con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio de exploración opcional: implementar paginación

A medida que crezca la lista de juegos, será necesario habilitar la paginación. Utilizando las habilidades que has aprendido en este ejercicio, pide a Copilot que actualice el sitio para implementar la paginación. Algunas cuestiones a considerar en el código:

- Sigue las prácticas recomendadas existentes, incluido el uso de los archivos de instrucciones.
- Considera cómo quieres implementar la paginación: si quieres permitir a la persona usuaria seleccionar el tamaño de página o si debe quedar definido de forma fija.
- Cuando crees el aviso, asegúrate de proporcionar a Copilot la orientación necesaria para generar la implementación como deseas.
- Puede que tengas que iterar con GitHub Copilot, solicitar cambios y proporcionar contexto. ¡Así es como suele funcionar el trabajo con Copilot!

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
