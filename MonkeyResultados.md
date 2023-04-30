# Monkey Testing

## Ejecución
Para la ejecución del monkey-cypress se modificó el archivo fuente para que cambiara la distribución de los eventos de la siguiente manera.

`"pctClicks":27,`
`"pctScroll":1,`
`"pctSelectors":16,`
`"pctKeys":24,`
`"pctSpKeys":16,`
`"pctPgNav":16`

Ya que entregaba falsos positivos cuando hacía scroll en páginas que no lo admitián, por otra parte, se modifica el monkey para que no navegue en páginas que no hagan parte del dominio original.

El código completo de la modificación lo pueden mirar en este repositorio en la carpeta monkey-cypress así como los resultados obtenidos.

## Descripción

* Cómo se puede observar en los resultados el Monkey no es capaz de ingresar al administrador con usuario y contraseña por lo que la prueba se hace exclusivamente en las páginas administradas.
* Se lanzaron 100 eventos en 49 segundos, Teniendo en cuenta al configuración que aplicamos.
* Muchos eventos no son válidos, ya que intentan ejecutar donde no es permitido. Por ejemplo, un key press sobre un elemento que no tiene hover.
![image](https://user-images.githubusercontent.com/124005780/235333124-b83f5d6f-e03c-4132-a339-fd3ac6f21903.png)
* En algunas ocasiones suceden eventos que rompen la prueba y no necesariamente son problema de la aplicación objeto de la prueba.

## Video de ejecución

https://user-images.githubusercontent.com/124005780/235332984-711a5929-2662-484c-aff2-79ec4f12d73d.mp4

## Problemas encontrados

* No se evidenciaron errores que pudieramos detectar con el Monkey