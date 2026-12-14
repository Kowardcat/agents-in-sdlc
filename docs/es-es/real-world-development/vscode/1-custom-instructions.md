---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma concreta —o si hay información general que Copilot debería conocer—, conviene asegurarse de que ese contexto esté disponible. Una de las principales formas de compartir contexto específico con Copilot es mediante [archivos de instrucciones][instruction-files], que permiten proporcionar esas indicaciones para la generación de código.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito por ruta;
- generarás el primer conjunto de datos para el filtrado (una función auxiliar de editoriales) con las instrucciones *actuales*;
- añadirás un nuevo estándar global al repositorio en `.github/copilot-instructions.md`;
- volverás a ejecutar el mismo aviso y comprobarás que el código generado adopta el nuevo estándar;
- confirmarás la actualización de las instrucciones y la porción de filtrado en `main` para que Copilot pueda usar las indicaciones actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede diferir de algunos estándares establecidos. Copilot no es determinista. El objetivo de este ejercicio es observar la *tendencia* al cambiar el comportamiento después de actualizar las instrucciones, no conseguir una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys dispone de un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y transmitir una sensación moderna.
- Debe añadirse documentación al código en forma de comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su finalidad.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que pueda entender mejor tu estilo de programación y tus requisitos. Esta potente función ayuda a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación preferidas, las bibliotecas que utilizas e incluso los tipos de comentarios que deseas incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos con contexto a nivel de tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones que se envía a Copilot para **cada** solicitud realizada en el repositorio. Este archivo debe contener información de nivel de proyecto: contexto relevante para la mayoría de las solicitudes de chat o CLI enviadas a Copilot. Puede incluir la tecnología utilizada, una descripción de lo que se está creando, las prácticas recomendadas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` se pueden crear para tareas concretas o tipos de archivo. Puedes utilizarlos para proporcionar directrices sobre lenguajes determinados (como TypeScript o Astro) o sobre tareas como crear un componente de interfaz o un nuevo conjunto de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en el IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para el autocompletado ni las sugerencias de edición siguiente.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot utilizan tanto los archivos del nivel de repositorio como los archivos `*.instructions.md` (con frontmatter `applyTo`) al generar código.
>
> Por último, Copilot [admite archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos los archivos AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

Una explicación completa sobre cómo crear archivos de instrucciones queda fuera del alcance del taller. Sin embargo, los ejemplos del proyecto de muestra muestran un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Usa archivos `*.instructions.md` para proporcionar instrucciones específicas sobre tipos de archivo (pruebas unitarias, componentes de Astro, capa de datos) o tareas concretas.
- Utiliza lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debe o no debe verse el código.

No existe una única forma de crear archivos de instrucciones, igual que no existe una única forma de usar la IA. Mediante la experimentación descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que use GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, es posible que encuentres archivos para numerosos tipos de tareas, como [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada entorno de trabajo los expone de una forma distinta (por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI); la lección correspondiente lo indicará cuando resulte relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio repleto de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas de este proyecto

Dedica un momento a leer los archivos de instrucciones que incluye este repositorio: hay un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md` para diversas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Examina el archivo y fíjate en la breve descripción del proyecto y en secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la directriz anidada sobre **GitHub Actions Workflows**. Estas indicaciones se aplican a cualquier interacción que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos de Astro, la capa de datos de Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` al principio: establece un patrón global (glob) relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. Aquí, cualquier archivo de pruebas de TypeScript (por ejemplo, uno que coincida con `**/*.test.ts`) será incluido.
5. Revisa las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones (como `unit-tests.instructions.md`) y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones más grandes en archivos reutilizables y más pequeños, además de indicar a Copilot ejemplos que puede seguir al generar código. (Las rutas de ese archivo son relativas al propio archivo de instrucciones y no a la raíz del repositorio).

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes, añadirás reglas para los comentarios de documentación TSDoc y las cabeceras de comentario de archivo.

## Crear una rama para los cambios

Vamos a seguir algunas prácticas recomendadas y crear una rama para los cambios.

1. Vuelve a tu codespace desde el ejercicio anterior.
2. Abre una terminal nueva pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama nueva y cámbiate a ella:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar Copilot Chat *antes* de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.
Para comprobar el efecto de las instrucciones personalizadas, empieza enviando un aviso con el archivo de instrucciones actual. Después, lo actualizarás y volverás a enviar el mismo aviso para observar la diferencia.

1. Cierra las pestañas del editor abiertas en ejercicios anteriores para que Copilot solo reciba el contexto que deseas.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe quedar la función auxiliar.
3. Selecciona **Agent** en el selector de agentes de la vista de Chat para que Copilot pueda aplicar cambios en los archivos.

   ![Captura de pantalla que muestra el selector de modo del agente en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía el siguiente aviso:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica las actualizaciones de código, que suelen abarcar el archivo de la función auxiliar y sus pruebas.
6. Observa que la función auxiliar propuesta es una función tipada que toma un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales: esto procede de las convenciones de la capa de datos de `.github/instructions/drizzle.instructions.md` (que se aplica a `src/lib/*.ts`).
7. Observa que al código propuesto le faltan los comentarios de documentación TSDoc y una cabecera de comentario a nivel de archivo.

> [!CAUTION]
> Como Copilot es probabilista, existe la posibilidad de que añada comentarios de documentación incluso sin indicárselo. Si ocurre, no pasa nada: el objetivo sigue siendo la mejora en la *consistencia* después de actualizar las instrucciones.

## Añadir un nuevo estándar de repositorio

Como se señaló anteriormente, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación del repositorio estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, que debería estar cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero todavía no incluye una regla para la documentación dentro del código, razón por la cual la función auxiliar generada no tenía comentarios de documentación.
3. Añade las siguientes líneas Markdown justo debajo de los estándares existentes para indicar a Copilot que añada cabeceras de comentario y comentarios de documentación TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en el ejercicio anterior, los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para directrices globales, o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas específicas. El archivo de nivel de repositorio es el lugar adecuado para estándares globales del proyecto, como la regla de comentarios de documentación que acabas de añadir.

## Volver a ejecutar el aviso y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para borrar el contexto.
2. Vuelve a `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía el **mismo aviso** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto empieza ahora con un bloque de comentarios similar a:

   ```typescript
   /**
    * Funciones auxiliares de acceso a datos de editoriales para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para obtener información de las editoriales desde la base de datos.
    */
   ```

5. Observa que la función propuesta ahora incluye un comentario TSDoc similar a:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
    * @param db - El cliente de base de datos Drizzle.
    * @returns Una promesa que resuelve con una matriz de objetos de editorial.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que se utilizará en el siguiente ejercicio.

## Confirmar las instrucciones y publicar la rama

Los archivos de instrucciones son como cualquier otro recurso del repositorio: se gestionan con el mismo enfoque de control de código fuente que cualquier otro elemento. Vamos a confirmar y publicar la rama en el repositorio.

1. Abre una nueva ventana de terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Desde el terminal, confirma que están presentes la actualización de las instrucciones y los cambios de la función auxiliar ejecutando:

   ```bash
   git status
   ```

3. Desde el terminal, prepara y confirma la actualización de las instrucciones y todos los archivos que Copilot haya cambiado para establecer la base de la función auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra actualizaciones adicionales de soporte (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Desde el terminal, publica la rama en el repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y fusionar una solicitud de incorporación de cambios

Con la rama publicada, debemos crear una solicitud de incorporación de cambios y vincularla a la incidencia del estándar de documentación en tu backlog. Podríamos hacerlo manualmente, pero Copilot puede hacerlo por nosotros mediante las herramientas de GitHub ya conectadas a tu proyecto. Vamos a pedir a Copilot que encuentre la incidencia, cree la PR para cerrarla y luego la fusione.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actúa en GitHub por ti. La plantilla del proyecto ya integra las herramientas de GitHub en tu entorno de trabajo, así que no tienes que configurar nada: la primera vez que Copilot utilice una, es posible que VS Code te solicite iniciar sesión en GitHub. Sigue las indicaciones para permitirlo. Aprenderás cómo funciona esta conexión (Model Context Protocol) en un ejercicio posterior.

1. Abre Copilot Chat dentro de tu codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista de Copilot Chat y asegúrate de que **Agent** esté seleccionado en el selector de agentes.
3. Pide a Copilot que encuentre la incidencia relacionada con la actualización de los archivos de instrucciones y cree una PR desde la rama actual que describa tanto la actualización de las instrucciones como la nueva base de la función auxiliar de editoriales:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot empezará a buscar la incidencia y a crear la PR.
5. Cuando se te solicite **Allow** para que Copilot realice acciones en GitHub en tu nombre, revisa el comando y selecciona **Allow** según corresponda.
6. Una vez creada la PR, pide a Copilot que la fusione en main y que vuelva a tu rama local main con el siguiente aviso:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se te solicite **Allow** para que Copilot realice acciones en GitHub y ejecute comandos de terminal en tu nombre, revisa el comando y selecciona **Allow** según corresponda.

¡Ya has creado y fusionado una solicitud de incorporación de cambios con ayuda de GitHub Copilot!

## Resumen y siguientes pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones de este proyecto y luego has usado Copilot Chat en VS Code para:

- enviar un aviso de generación de código y observar qué produce Copilot con las instrucciones *existentes*;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar el mismo aviso y comprobar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y la base de la función auxiliar en `main` para que el siguiente ejercicio pueda aprovecharlas.

A continuación, pondrás esas instrucciones en práctica en el [modo agente][next-lesson] mientras Copilot añade una nueva función en todo el código base.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas para GitHub Copilot][personal-instructions]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
