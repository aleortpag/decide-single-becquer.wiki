En este apartado pretende detallar como se han utilizado distintas herramientas en los procesos de construcción e integración continua.

## GitHub

El repositorio del código fuente es gestionado mediante la plataforma de GitHub, con un único repositorio común generado mediante un fork al repositorio de la asignatura.

Existe una rama master, de la cual se obtienen cuantas ramas se estimen oportunas, atendiendo al plan de gestión del código fuente.

Antes del mergeo de las ramas, se realizará una revisión de los commits, y del correcto funcionamiento del cambio/incremento, por parte de otro miembro del equipo, después se avisa al Project Manager, y se realiza el mergeo

## Codacy

El control de la calidad del código fuente se ha efectuado mediante la plataforma Codacy, que se encuentra configurada conforme al repositorio común con el objetivo de medir la calidad del código desarrollado, así como otros aspectos que se consideran importante.

Tras cada subida al repositorio, se produce un análisis del código en la herramienta Codacy sobre la rama concreta implementada. De este análisis, se deben observar una serie de factores para que se considere como válida y cumpla con los criterios de calidad establecidos.

Estos parámetros son:

    Grade: Visión general sobre la calidad de la build realizada. La nota obtenida debe ser C o superior para ser considerada válida.
    Coverage: Porcentaje del código que se encuentra cubierto por las pruebas desarrolladas. Debe ser superior al 60% para que se considere válida.
    Duplication: Cantidad de código duplicado en el proyecto. Debe ser inferior al 10% para que se considere válida.
    Complex: Cantidad de ficheros que se consideran complejos. Debe ser inferior al 10% para que se considere válida.
    Issues: Cantidad de problemas encontrados en el código fuente. Debe ser inferior al 50% para que se considere válida en función de la complejidad, objetivo y duración del proyecto. Idealmente, el porcentaje adecuado sería del 20%.
