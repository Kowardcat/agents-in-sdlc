---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, trabaja de forma autónoma: explora el código base, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code ofrece una vista continua de cada llamada a herramienta y cada edición de archivo. Puedes revisar cada comparación en línea, aceptar o rechazar cambios individuales y orientar la conversación con avisos de seguimiento para perfeccionar o ampliar el trabajo sin salir del editor.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones propuestas;
- orientarás al agente durante la sesión para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad que utilizaste en el [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha realizado una solicitud adicional: también quiere un control de modo claro para las personas que consideren demasiado oscuro el tema predeterminado. En lugar de empezar una conversación nueva desde cero, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso que realiza el agente: los archivos que explora, los comandos que ejecuta y las modificaciones que propone. Cada edición de archivo aparece en línea en el chat con una comparación y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada a herramienta. Verás lecturas de archivos, modificaciones y cualquier comando de terminal que solicite ejecutar.
3. Cuando el agente proponga editar un archivo, aparecerá una comparación en línea:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertir el cambio y dejar que el agente pruebe otra opción.
4. También puedes abrir el indicador **Files changed** situado en la parte superior del chat para ver el conjunto completo de archivos que el agente ha modificado durante la sesión.

> [!NOTE]
> Si una llamada a herramienta solicita permiso (por ejemplo, para ejecutar un comando de terminal), el agente se pausará y mostrará un aviso **Allow**. Aprueba únicamente los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resume los cambios realizados.

## Orientar al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir un control de modo claro. Como continúas en la misma sesión de chat, el agente conserva todo el contexto del trabajo anterior, incluidos los componentes que ha tocado, el enfoque de estilos utilizado y el patrón de almacenamiento local establecido.

1. En el campo de entrada de Copilot Chat, envía el siguiente aviso de seguimiento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente retomará el trabajo donde lo dejó, explorará los cambios que ya realizó y propondrá las incorporaciones necesarias para el modo claro.
3. Revisa cada modificación nueva a medida que se aplica, igual que hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** en cada comparación.
4. Si el agente toma una dirección que no deseas —por ejemplo, intenta cambiar el CSS de los controles de una forma que no te convence— puedes detenerlo con el botón **Stop** junto al campo de entrada del chat y luego enviar un aviso de seguimiento que aclare tus instrucciones.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Utiliza avisos de seguimiento para solicitar ajustes («simplifica el CSS: usa variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer control; integra el modo claro en el panel de ajustes existente») o ampliar el alcance («también añade accesos rápidos de teclado para ambos controles»).

## Revisar el conjunto de trabajo

Antes de confirmar el trabajo, realiza una comprobación rápida de todo lo que el agente ha modificado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver actualizaciones en los componentes de Astro, los estilos y las pruebas relacionadas.
3. Abre algunos archivos modificados y examina las comparaciones. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel de Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: has revisado cada modificación de archivo a medida que aparecía, has aceptado o rechazado cambios y has enviado avisos de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real;
- cómo aceptar y rechazar modificaciones individuales;
- cómo orientar una sesión a mitad de ejecución mediante avisos de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado local a lo largo de este laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
