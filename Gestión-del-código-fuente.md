Dentro de la gestión del código fuente, describimos la estrategia de ramas y la política de commits.

## Estrategia de ramas
La estrategia de ramas que vamos a usar se basará en GitFlow, la cual indicará cómo se crearán, usarán y llamarán las propias ramas. Tendremos una rama central “develop” desde la cual partirán cada una de las ramas referentes a las issues.
Para estas ramas la nomenclatura a seguir será la siguiente:

**[Tipo] - [X]**

Donde:
Tipo: es el tipo de rama, concretamente habrá dos tipos: feat o hotfix.
* X: es el número de la issue a implementar.
* Se añade el ejemplo de una rama que siga las reglas definidas:
	feat - 2


## Patrón de commits
Con el propósito de seguir unas buenas prácticas se ha definido un patrón que se seguirá estrictamente a la hora de realizar cada commit al repositorio. 
En primer lugar, todos los verbos que aparezcan en el mensaje de commit deben estar en presente.
Para los commits  la nomenclatura a seguir será la siguiente:

**[X] - [prefijo] ([descripción])**

Donde:
* X: es el id de la issue asociada
* prefijo: seria uno de los siguientes
  * feature: se añade una nueva funcionalidad al repositorio.
  * fix: se realizan cambios para arreglar una funcionalidad que no operaba correctamente. 
  * test: se añade la implementación de un test de la aplicación.
  * doc: se añade un documento al repositorio.
* descripción:  pequeño resumen de que se aquello que se ha modificado

Se añade el ejemplo de un commit que siga las reglas definidas:

**002 - feature (añadido pintado de gráficas y estudio de datos)**

Siempre que se realice un commit a una rama, antes de realizar el merge de la misma se realizará una revisión por parte de otro compañero del equipo, para asegurar el correcto funcionamiento del incremento y la claridad y limpieza del código añadido.

