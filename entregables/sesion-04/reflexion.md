El prompt hace bien "su trabajo": en minutos tienes un backlog con formato, criterios y agrupación. Pero solo el formato, el business logic aun tiene muchos gaps y aún necesita mucho trabajo humano.

El indicador más honesto de eso son las etiquetas *(asumido)*. Cada una es una decisión que nadie ha tomado todavía. En la story más simple del backlog —crear una tarea— encontramos diez gaps, y algunos no son triviales: la granularidad de la fecha límite o la zona horaria afectan a tres módulos distintos. El PRD ya los marcaba como riesgo, y aun así las stories los ignoraron. La IA no los vio porque lee cada story por separado; no piensa en cascada.

De ahí la conclusión que más me importa: 

Esto no es:

prompt → implementar 

Debe ser:

PRD → [IA] stories borrador → poke-holes → resolver gaps → stories listas para desarrollo


