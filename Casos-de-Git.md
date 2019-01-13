# Como usar GIT

**Cuando quiero subir un cambio**

Actualizar el repositorio (meter la rama origin/master en tu master):

```git pull --rebase```

Creo una rama en la que voy a realizar los cambios (nunca cambio ningún fichero en la rama master).
 
```git branch NOMBRE_RAMA```

Después me cambio a esa rama:

```git checkout NOMBRE_RAMA```

Hago todos los cambios necesarios:
1. Si tengo que añadir un archivo: ```git add RUTA_ARCHIVO```
2. Si tengo que hacer un commit (si un cambio lógico lleva más de un archivo, se separan por espacios los nombres de los archivos): ```git commit RUTA_ARCHIVO```

Subo la rama al servidor:

```git push origin NOMBRE_RAMA_REMOTA```

**Cuando el cambio ya ha sido revisado y todo está correcto**, nos situamos en la rama master:

```git checkout master```

Hacemos el merge de la rama local del cambio con la rama local master:

```git merge NOMBRE_RAMA master --no-ff```

Subimos la rama local master a la rama origin/master:

```git push origin master```

**Cuando tengo que revisar el cambio de un compañero**

Nos bajamos la rama remota que ha subido el compañero (desde la rama master). Con esto se te crea una rama en local:

```git pull origin```  
```git checkout NOMBRE_RAMA_COMPAÑERO```

Ejecutar las pruebas, ver el checklist, ver la app con el cambio funcionando…

**Cuando tenemos que subir los cambios de DECIDE_EUROPA_CABINA a DECIDE_EUROPA**

Nos situamos en la rama del cambio que queremos subir (Una vez está subida a Decide-Europa-Cabina y está probada):

```git checkout NOMBRE_RAMA```

Borras en esa rama los archivos que darían conflicto, estos son: settings.py, travis.yml

Intentas traerte a tu rama los cambios de Decide-Europa, para evitar conflictos en el propio repositorio de Decide-Europa:

```git checkout remotes/upstream/master – RUTA_SETTINGS.PY RUTA_TRAVIS.YML```

Haces el commit de estos dos archivos:

git commit RUTA_SETTINGS RUTA_TRAVIS

Subes la rama que acabas de actualizar (con los cambios de DECIDE_EUROPA) a DECIDE_EUROPA_CABINA

```git push origin NOMBRE_RAMA_REMOTA```

Desde github, desde la vista de las ramas, haces un pull request de la RAMA_REMOTA que quieres a la rama master de DECIDE_EUROPA

**Cuando tenemos que traernos los cambios de DECIDE_EUROPA a DECIDE_EUROPA_CABINA**

Estando en la rama master. Enlazamos el repositorio DECIDE_EUROPA con nuestro repositorio local (se hace solo una vez):

```git remote add upstream git@github.com:decide-europa/decide-europa.git```

Traemos los cambios de la rama upstream/master a nuestra rama local master

```git pull upstream master --rebase```

Subimos los cambios de nuestra rama local master a la rama master de DECIDE_EUROPA_CABINA

```git push```
