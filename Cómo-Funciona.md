### Modelo Relacional
![Modelo Relacional PetSaviors](https://cloud.githubusercontent.com/assets/7193395/7340206/5533208a-ec45-11e4-927f-8a474ac79082.png)
([Ampliar Imagen](https://cloud.githubusercontent.com/assets/7193395/7340206/5533208a-ec45-11e4-927f-8a474ac79082.png))

### Estructura de directorios MVC
![Assets](https://cloud.githubusercontent.com/assets/7193395/7340270/fcebdd52-ec46-11e4-9203-9bc6142272e9.png)

* **Módulo Angular `PetSaviorsApp`** Este maneja los controladores, servicios, rutas, permisos y todo lo relevante a manejo de variables y funciones.

* **PetSaviorsApp `config`** Utiliza el módulo **[ngRoute](https://docs.angularjs.org/api/ngRoute)** para manejar las rutas de acceso de la aplicación, básicamente utiliza la estructura `$routeProvider.when(path,route||template)`, cada vez que se cambia el `path` se le asigna una estructura, su controlador y el estilo (css), actualizando así el `ng-view` del `index.html`.

* **PetSaviorsApp `run`** Verifica que el usuario haya iniciado sesión, de lo contrario no tendrá acceso a los demás path de la aplicación.

* **PetSaviorsApp - Controller `inicioCtrl`** Utiliza la función `ingresar` para inicializar el sessionStorage y verificar si el usuario inició sesión o no.

* **PetSaviorsApp - Controller `loginCtrl`** hace un llamado a `loginService` con la función `login` que hace un post de los datos ingresados en el login y si se encuentra en la base de datos almacena una variable user en el sessionstorage que contiene los datos temporales del usuario.