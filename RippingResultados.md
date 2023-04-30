# Ripuppet Testing

## Ejecución
Para la ejecución del Ripuppet se actualizó las dependencias de el archivo packaje.json dejándolo así:

```
"dependencies": {
    "faker": "^5.5.3",
    "node-html-parser": "^6.1.5",
    "playwright": "^1.33.0",
    "tiny-server": "^1.1.1"
  }
```
Para que se pudiera ejecutar con node v18

Luego se modificó el archivo index.js para que solo navegara en páginas del dominio principal, que omitiera el click del forgot password en el formulario de login y que omitiera el despliegue de popups de búsqueda (se queda haciendo eventos sin cerrar ese popup).

El código completo de la modificación lo pueden mirar en este repositorio en la carpeta ripuppet así como los resultados obtenidos.

## Descripción

* La cantidad de páginas descubiertas (473 páginas) es mucho mayor en comparación con el monkey-cypress
* El tiempo de ejecución del ripping fue de apróximadamente 30 minutos.
* A veces el Ripper no es capaz de cerrar los modals creados en javascript ni los diálogos (por ejemplo al intentar subir un archivo).
* El timeout para lo eventos inválidos debimos modificarlo para que fueran 5 segundos, de lo contrario el tiempo de ejecución se habría autentado drásticamente.
* Comparativamente con el Monkey evaluó muchas más páginas, tanto de Front (creadas con el administrador) como del propio administrador.
* Se pueden evaluar páginas que están protegidas a través de un proceso de autenticación / autorización. (Soporte para login)
* Guarda en un repositorio temporal el DOM de cada una de las páginas navegadas para evitar procesarlas nuevamente.
* Se crea un Grafo con todas las posibles conexiones de los links navegados. (Ver resultados)

## Problemas encontrados

* No se evidenciaron errores que pudieramos detectar con el Ripper