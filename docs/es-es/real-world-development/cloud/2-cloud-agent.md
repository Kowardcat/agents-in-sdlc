---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que muy pocas organizaciones —si alguna— no tengan problemas con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funciones que llevan tiempo en el backlog porque simplemente no había tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Una vez finalizado el trabajo, genera una solicitud de incorporación de cambios en borrador lista para que un desarrollador la revise. Esto permite delegar tareas tediosas y acelerar el proceso de desarrollo, además de liberar a los desarrolladores para que se concentren en objetivos de mayor alcance.

Explorarás los siguientes aspectos con el agente en la nube de Copilot:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- la importancia de definir incidencias con un alcance claro;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene algo de deuda técnica que le gustaría resolver. Los contratistas contratados inicialmente para crear la primera versión del sitio dejaron la documentación en un estado poco adecuado —y, de hecho, era prácticamente inexistente. Como primer paso, quieren que se añadan comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño está preparado para mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre juegos relacionados —otros títulos de la misma categoría— para que las personas puedan seguir explorando. Todavía no necesitan una implementación pulida: quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esto supone un bloqueo, aunque existen otros asuntos con mayor prioridad en este momento.

Ambos son ejemplos de tareas que pueden acabar quedando en segundo plano y que son ideales para asignarlas al agente en la nube de Copilot. El agente puede trabajarlas de forma asincrónica, permitiendo al desarrollador centrarse en otras tareas y volver después para revisar el trabajo de Copilot y comprobar que todo es como se esperaba.

## Presentación del agente en la nube de GitHub Copilot

[El agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma muy similar a un desarrollador humano. Como ocurre con el trabajo humano, puede hacerse de varias maneras, incluida la [asignación de una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Una vez asignada, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y empieza a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras esté en curso o después de finalizarla. Cuando esté lista para que revises la solución propuesta, te etiquetará en la solicitud de incorporación de cambios.

## La importancia de unas instrucciones bien delimitadas

GitHub Copilot no incorpora ninguna magia: no puedes saltarte el razonamiento. Incluso las operaciones que parecen sencillas adquieren complejidad al profundizar en ellas, así que [ten cuidado al definir el alcance de las tareas para el agente en la nube de Copilot][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque sobre la marcha. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentan las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado una práctica con instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápidamente. Antes de asignar trabajo al agente en la nube de Copilot, consulta los archivos de instrucciones incluidos en este repositorio para poder observar su efecto más adelante.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre las convenciones de TypeScript y los comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que delimita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la sección siguiente, revisa la solicitud de incorporación de cambios resultante en busca de comentarios de documentación TSDoc, convenciones de TypeScript y cabeceras de comentario. Estos elementos proceden de los archivos de instrucciones. Lo volveremos a indicar al revisar las solicitudes de incorporación de cambios en un ejercicio posterior.

## Configurar el entorno de desarrollo del agente en la nube de Copilot

Crear código, independientemente de quién participe, suele requerir un entorno específico y ejecutar algunos scripts de configuración para asegurarse de que todo está en buen estado. Lo mismo ocurre al asignar tareas a Copilot, que las realiza de forma similar a un ingeniero de software.

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno para realizar su trabajo. Puedes personalizar este entorno creando un [flujo de trabajo de configuración especial][setup-workflow], configurado en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. Esto le permite acceder a las herramientas de desarrollo y a las dependencias necesarias. Este flujo ya está preconfigurado en el laboratorio para facilitarlo y permitir esta actividad de aprendizaje. Asegura que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios del navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña «Actions» del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en estos pasos, Copilot lo hará automáticamente después de que finalicen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (la aplicación completa es ahora Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y llena la base de datos SQLite local para que las compilaciones y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

Parece cualquier otro archivo de flujo de trabajo de GitHub, pero tiene algunos aspectos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. GitHub Actions lo ejecuta antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- Observa el desencadenador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** de tu repositorio. Esto es útil para comprobar que el flujo de trabajo se ejecuta correctamente en lugar de esperar a que lo haga Copilot.

## Añadir documentación

Aunque todos entienden la importancia de la documentación, la mayoría de los proyectos tienen información desactualizada o carecen de ella por completo. Este es el tipo de deuda técnica que suele quedar sin abordar y que ralentiza la productividad, dificulta el mantenimiento del código base y dificulta la incorporación de nuevos desarrolladores al equipo. Por suerte, Copilot destaca en la creación de documentación y esta es una incidencia perfecta para asignar al agente en la nube. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio futuro volverás a revisar su trabajo.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de incidencias.
4. Selecciona **Blank issue** para crear una incidencia en blanco.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece la **Description** con:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En el lado derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

  ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

  ![Detalles de la asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién generada, cuyo título será similar a `[WIP]: Code lacks documentation`. Si no aparece ninguna solicitud nueva en la lista, espera uno o dos minutos y actualiza la ventana del navegador.
12. Después de unos minutos, deberías ver que Copilot ha creado una lista de tareas pendientes.

> [!NOTE]
> La lista de tareas pendientes de Copilot puede tardar varios minutos en aparecer en la solicitud de incorporación de cambios. Copilot está creando su entorno (ejecutando el flujo de trabajo destacado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud de incorporación de cambios y verás una actualización que indica que Copilot ha empezado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot resuelve el problema. Esto incluye explorar el código y entender el estado, pausar para reflexionar y decidir el plan adecuado y crear código.

Este proceso puede tardar varios minutos. Uno de los objetivos principales del agente en la nube de Copilot es permitir que realice tareas de forma asincrónica y te libere para centrarte en otras tareas. Vamos a aprovechar esa característica asignando otra tarea al agente y, a la vez, dedicando nuestra atención a escribir código para añadir funciones a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles del juego

Como se ha señalado, una de las grandes ventajas del agente en la nube de Copilot es la posibilidad de repartir el trabajo: puedes concentrarte en un conjunto de tareas mientras él se ocupa de otro. Aunque añadir una sección de juegos relacionados para el equipo de diseño quizá no lleve mucho tiempo, sigue siendo tiempo que podría utilizarse en otras tareas. ¡Asignémosla al agente en la nube de Copilot!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de incidencias.
4. Selecciona **Blank issue** para usar la plantilla en blanco.
5. Establece el **Title** como: `Show related games on the game details page`
6. Establece la **Description** con:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el lado derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

  ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver una serie de 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda solicitud! El agente en la nube de Copilot funciona de forma similar a un ingeniero de software, así que no hace falta supervisarlo activamente: basta con revisar su trabajo una vez finalizado. Ahora centremos nuestra atención en crear y usar agentes personalizados.

## Resumen y siguientes pasos

Esta lección ha explorado [el agente en la nube de GitHub Copilot][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las realice de forma asincrónica. Puedes usar Copilot para resolver deuda técnica, crear nuevas funciones o ayudar a migrar código de un framework a otro.

Has explorado estos conceptos:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- la importancia de delimitar claramente las incidencias;
- asignar incidencias a Copilot.

Con el agente en la nube trabajando diligentemente en segundo plano, ahora podemos centrarnos en crear y utilizar agentes personalizados. [El agente en la nube de Copilot también puede usar servidores MCP][cloud-agent-mcp] y tiene instrucciones personalizadas disponibles, que hemos explorado en módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
