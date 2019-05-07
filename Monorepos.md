### Guías Lerna y Monorepos
Una excelente guía para manejar monorepos con **Lerna**:

``` https://blog.kaleidos.net/2018/11/20/Monorepos-con-Lerna/ ```

Configuración de Lerna y Typescript con NodeJS:

``` https://blog.logrocket.com/setting-up-a-monorepo-with-lerna-for-a-typescript-project-b6a81fe8e4f8 ```

### Resumen:
1. Para generar una primera versión de nuestros paquetes (Ejemplo tenemos paquete: test1, test2, test3), debemos realizar lo siguiente antes de continuar, por un lado tenemos que añadir un repo remoto (git remote add...) comiteamos y hacemos push.

2. Ejecutamos `lerna changed` que nos informa que los paquetes test1, test2 y test3 están preparados para publicarse.

3. Ahora publicamos, para ello ejecutamos `lerna version`, lo cual nos genera un tag de la versión correspondiente al paquete y lo publica en git. Lo primero que hace es decirnos qué tipo de versión queremos lanzar (patch, minor, major etc), en nuestro caso elegimos major la 1.0.0, pero como es el valor por defecto del npm init los package.json no son modificados. Lerna nos creará el tag 1.0.0 y hace push en nuestro repo.

_Existe una alternativa a `lerna version` que es `lerna publish` que además de actualizar nuestro repo actualizará nuestras biblotecas en npm._

A continuación, haremos cambios en nuestras dependencias para ver cómo lo maneja Lerna...

1. Realizamos los cambios necesarios.

2. Hacemos commit, push y volvemos a ejecutar `lerna changed`.

3. Publicamos la nueva versión con `lerna version`, esta vez como una minor.

**Anexos**:

Por último, otro comando muy práctico es ```lerna add``` que nos permite añadir dependencias en uno o varios de nuestros paquetes.

Por ejemplo, si ejecutamos ```lerna add babel-core``` nos añadirá ```babel-core``` en nuestros 3 paquetes, pero si solo queremos hacerlo en uno podemos indicarle un scope ```lerna add babel-core --scope=test2```.
