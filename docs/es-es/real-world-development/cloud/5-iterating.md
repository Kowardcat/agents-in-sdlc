---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Pediste a Copilot que añadiera documentación al código, creara una función de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella e implementara funciones de accesibilidad, incluidos los controles de modo de alto contraste y modo claro. Vamos a explorar los cambios de código y, si fuera necesario, proporcionar a Copilot comentarios para mejorar su trabajo.

### Escenario

Como se ha destacado varias veces, los fundamentos del diseño de software y DevOps no cambian con la incorporación de IA generativa. Siempre queremos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con eso en mente, vamos a revisar las sugerencias de GitHub Copilot para crear la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Como el agente en la nube de Copilot realiza sus tareas de forma asincrónica y sin supervisión, se han establecido determinadas restricciones de seguridad para garantizar que todo siga siendo seguro. Estas incluyen:

- Copilot solo tiene acceso de lectura a tu repositorio y acceso de escritura **solo** a la rama que utilizará para su código.
- El agente en la nube se ejecuta dentro de GitHub Actions, donde crea un entorno separado y temporal en el que trabajar.
- Todos los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de poder ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos por explorar la primera solicitud de incorporación de cambios (PR) generada por el agente en la nube de GitHub Copilot: la que añade documentación a tu código. Realizarás esta tarea mediante la interfaz estándar de solicitudes de incorporación de cambios de GitHub.com.

> [!NOTE]
> Al explorar la PR puedes ver una advertencia indicando que GitHub Copilot está bloqueado por un cortafuegos. Esto **es esperado**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el cortafuegos del agente en la nube de Copilot][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud cuyo título sea similar a **Add missing documentation** o algo más descriptivo.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Esto puede tardar unos minutos, así que puedes tomarte un descanso o reflexionar sobre todo lo aprendido hasta ahora.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina el código actualizado, que incluye los comentarios de documentación TSDoc recién creados y otra documentación. Los cambios exactos variarán.

    Mientras revisas los cambios, busca comentarios de documentación TSDoc, convenciones de TypeScript y cabeceras de comentarios. Proceden de los archivos de instrucciones personalizados que revisaste al inicio del ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que informa de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto deberían superar las pruebas de la aplicación Astro única. Esto puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una vía de sentido único. También puedes etiquetar a Copilot en comentarios —como harías con otros miembros del equipo— dentro de la solicitud o en comentarios de línea sobre el código. Copilot verá estos comentarios y activará una nueva sesión para atenderlos. Debido a los resultados no deterministas, no podemos proporcionar un texto prescriptivo de lo que debes solicitar. Algunas ideas de cambios que puedes pedir a Copilot incluyen:

- Añadir cabeceras de comentario al principio de cada archivo de código con una breve descripción de su finalidad.
- Añadir comentarios de documentación TSDoc a los archivos de TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier usuario. Utiliza una de las ideas anteriores u otra sugerencia sobre documentación que te gustaría ver en el código base.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo. Verás cómo inicia una nueva sesión para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud de incorporación de cambios.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, debería aparecer una confirmación nueva en la solicitud de incorporación de cambios.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés satisfecho. Cuando lo estés, convierte la PR de borrador a lista para revisión y fusiónala en la rama principal.

![Convertir la PR a lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Volvamos a la PR que Copilot generó para resolver nuestra incidencia sobre cómo mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Show related games on the game details page** o algo más descriptivo.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador que informa de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo a la espera de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto deberían superar las pruebas de la aplicación Astro única. Esto puede tardar unos minutos.
9. **Opcional:** También puedes cambiar a esta rama en tu Codespace para realizar una prueba manual de la función de juegos relacionados. Navega hasta tu Codespace, abre el terminal y ejecuta los siguientes comandos (reemplaza `<branch-name>` por el nombre de la rama creada por Copilot, por ejemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

¡Copilot ha creado la función de juegos relacionados! Al igual que antes, puedes trabajar de forma iterativa con el agente en la nube de Copilot para solicitar actualizaciones. Por ejemplo, quizá quieras pedir a Copilot que ajuste cuántos juegos relacionados se muestran o que se asegure de que se añaden cabeceras de comentario y comentarios de documentación TSDoc (recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas). Como antes, puedes realizar estas solicitudes añadiendo un nuevo comentario en la pestaña **Conversation**, que Copilot verá y utilizará para iniciar una nueva sesión.

## Revisar las funciones de accesibilidad

Por último, vamos a revisar las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste que asignaste en el ejercicio 3 como el modo claro solicitado en el centro de control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Add high contrast mode to website** o algo más descriptivo.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Esto puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - Los componentes de interfaz del control para cambiar entre modos;
   - El uso del almacenamiento local para conservar las preferencias del usuario;
   - Los cambios de CSS o estilos para los modos de alto contraste y claro;
   - Los atributos de accesibilidad (etiquetas ARIA, navegación por teclado, etc.);
   - El código JavaScript/TypeScript que gestiona el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que informa de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto deberían superar las pruebas de la aplicación Astro única. Esto puede tardar unos minutos.
10. **Opcional:** Puedes cambiar a esta rama en tu Codespace para probar manualmente las funciones de accesibilidad. Navega hasta tu Codespace, abre el terminal y ejecuta los siguientes comandos (reemplaza `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba en el navegador los controles de los modos de alto contraste y claro para comprobar que funcionan como se espera y que persisten al recargar la página.

Observa cómo el agente personalizado de accesibilidad ayudó a orientar a Copilot para implementar estas funciones siguiendo las prácticas recomendadas de accesibilidad. Si encuentras alguna cuestión o mejora relacionada con la accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar actualizaciones, igual que hiciste con las PR anteriores.

## Ejercicio opcional: seguir delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales del backlog y dedicar tu atención a otras tareas. Para crear ese hábito, registra algunas incidencias más en tu repositorio y asígnalas a Copilot. Algunas ideas:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la página de la lista de juegos.
- Añadir validación de entradas y gestión de errores a las funciones auxiliares de acceso a datos.

## Resumen

Has completado el itinerario del agente en la nube. A lo largo de estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizadas que incluye este repositorio** para observar su efecto en la salida posterior del agente en la nube.
- **Has asignado incidencias al agente en la nube de Copilot** y has visto cómo configura su entorno, planifica y ejecuta el trabajo de forma asincrónica.
- **Has creado y utilizado un agente personalizado** para la accesibilidad, añadiendo controles de modo de alto contraste y modo claro.
- **Has utilizado la página de agentes de Copilot como centro de control** para supervisar y orientar la sesión de accesibilidad mientras estaba en curso.
- **Has revisado e iterado sobre las solicitudes de incorporación de cambios del agente en la nube**, etiquetando a `@copilot` para solicitar cambios y aprobar flujos de trabajo.

## Revisión y siguientes pasos

Has completado el itinerario del agente en la nube. Si quieres seguir explorando, los demás itinerarios complementan lo practicado aquí:

- 🖥️ **[Itinerario de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde tu IDE.
- 💻 **[Itinerario de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de control de calidad, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente en la nube.

En tu propio repositorio, prueba estas ideas de seguimiento:

- Asigna al agente en la nube una incidencia de refactorización o de cobertura de pruebas.
- Crea un agente personalizado para otro dominio.
- Configura `copilot-setup-steps.yml` para otra tecnología.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube de Copilot][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
