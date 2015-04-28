## Agregar una Página
### Paso 1
![](https://cloud.githubusercontent.com/assets/7193395/7359056/a5e2a7a0-ecf7-11e4-89c0-d2756976462a.png)
[Ampliar Imagen](https://cloud.githubusercontent.com/assets/7193395/7359056/a5e2a7a0-ecf7-11e4-89c0-d2756976462a.png)

Agregar en `partials` el html con el tag de la página como sale en la imagen cambiando inicio por la página en la que trabajan.

### Paso 2
![](https://cloud.githubusercontent.com/assets/7193395/7359058/a5e569fe-ecf7-11e4-99dd-e4c52bafc74e.png)


Poner en `js/directives` lo mismo de la imagen solo cambiando todo lo que diga inicio y guardarla como `.js`.

### Paso 3
![](https://cloud.githubusercontent.com/assets/7193395/7359057/a5e48a66-ecf7-11e4-8f13-a804fb0f64f3.png)

En `partials/templates` usar el formato de `nombre_página.tmp.html` y muy importante solo se ponen las cosas que estan DENTRO del body de la página en la que trabajaron.

### Paso 4
![](https://cloud.githubusercontent.com/assets/7193395/7359059/a5e6549a-ecf7-11e4-86b2-ffe88cb24c45.png)

En index.html hay comentarios que dicen directives, controllers y services agregar ahí la ruta del archivo .js del paso 2.

### Paso 5

![](https://cloud.githubusercontent.com/assets/7193395/7359061/a5e98804-ecf7-11e4-9df0-50d5ceb19522.png)

En la carpeta `js/` modificar el `app.js` y agregar los mismos formatos de los $routeprovider.when con los datos de la página que están agregando. Solo que todo lo que agreguen que sea antes de $routeProvider.otherwise. Ojo que donde dice controller hay que seguir el siguiente paso porque si lo prueban así les da error.

### Paso 6

![](https://cloud.githubusercontent.com/assets/7193395/7359060/a5e8c964-ecf7-11e4-9ccb-965c8abc5e2c.png)

Agregar a `js/controllers` el controlador que queria llamar en el punto anterior. Lo que hay en function(...variables...) busquen que es $scope (como un super manejador de variables) y $location (combiar las rutas de la progra) en Angular.

### Paso 7

![](https://cloud.githubusercontent.com/assets/7193395/7359062/a5f808f2-ecf7-11e4-8d12-b589ca22d05f.png)

Agregar el controller al index.html, me pasaba constantemente que no lo ponía, por aquello.

### Paso 8

![](https://cloud.githubusercontent.com/assets/7193395/7359063/a5fa871c-ecf7-11e4-9193-7bf46621d7b8.png)

Esto es algo de lo más importante, porque esto es lo que se hacen las funciones principales, $scope maneja las variables de los ng-model (busquen como funciona) o funciones de los ng-click (más que todo cuando se hace click a un tag), o sea el $scope maneja tanto variables como funciones, $location maneja las rutas con la función $location.path('/login') donde '/login' es como le pusieron en el archivo app.js cuando pusieron $routeprovider.when('/login',....).

$http hace los post y get de los php y cuando se llama el `.success(function(msg){-lo que quiera que haga como resultado del php})` el `msg` es por ejemplo si en el php hay un echo o un print, lo que se imprimió se guarda ahí, digamos una utilidad podría ser if (msg === 'insertado') es porque el php imprimio 'insertado'.

