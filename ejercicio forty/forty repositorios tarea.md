# Trabajo Forty

## Trabajo en Local

1. Inicializa un nuevo repositorio Git en una carpeta llamada "forty" y agrega los archivos proporcionados en el aula virtual.

   ```bash
   git init
   ```

   ![image-20251030183457884](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183457884.png)

   ```bash
   git add .
   ```
   
   ![image-20251030183515176](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183515176.png)
   
   ```bash
   git commit -m "Archivos inicales del proyecto"
   ```
   
   ![image-20251030183542314](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183542314.png)
   
   2.Renombra la rama master a `main
   
   ```bash
   git branch -M main
   ```
   
   ![image-20251030183710825](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183710825.png)


3. Haz que los ficheros `README.txt` , `LICENSE.txt` y `passwords.txt` sean ignorados por el control de versiones

   ```bash
   notepad .gitignore
   git add .gitignore
   git rm --cached README.txt
   git commit -m "configuracion ignorar README y LICENSE"
   git ls-files --others -i --exclude-standard
   ```

   ![image-20251030183746499](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183746499.png)

   ![image-20251030183815894](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183815894.png)

4. Crea el archivo passwords.txt . Comprueba que el control de versiones lo ignora

   ```bash
   git add .
   git status
   git ls-files --others -i --exclude-standard
   ```

   ![image-20251030183832697](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030183832697.png)


5. Crea una rama llamada "feature-content" . Muévete a esa rama. Cambia, en la línea 3477, el font-size por 1.5em en el archivo main.css . Confirma cambios y haz commit. Muestra los logs de la forma más gráfica posible.

   ```bash
   git checkout -b feature-content
   git add . 
   git commit -m "	c	ambiado font-size a 1.5em en main.css"
   ```

   ![image-20251030184035351](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184035351.png)

   ```bash
   git log -oneline --graph --all
   ```

   ![image-20251030184104357](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184104357.png)6. Elimina el archivo "passwords.txt" en la carpeta forty . Verifica el estado del repositorio. Hay cambios pendientes?

   ```bash
   rm passwrods.txt
   git status
   ```

   ![image-20251030184448985](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184448985.png)

   7.Crea un nuevo archivo llamado " about.html ", partiendo del archivo generic.html y agrégalo al repositorio, haz un nuevo commit.

   ```bash
   cp generic.html about.html
   git add .
   git commit -m "Añadida la pagina about.html"
   ```

   ![image-20251030184558523](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184558523.png)

   8.Cambia a la rama main . Examina los logs del repositorio de forma gráfica.

   ```bash
   git checkout main
   ```

   ![image-20251030184615579](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184615579.png)

   9.Modifica algo en el archivo generic.html , comprueba que hay cambios, y realiza otro commit . Examina los logs del repositorio de forma gráfica.

   ```bash
   git status
   git add .
   git commit -m "Modificado generic.html en la linea 121"
   git log --oneline --grah --decorate --all
   ```

   ![image-20251030184639048](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184639048.png)10. Modifica algo en el fichero elements.html . Confirma los cambios, pero no hagas commit.

    ```bash
    git add elements.html
    git status 
    ```

    

![image-20251030184657954](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184657954.png)

11. Mira las diferencias de elements.html . Los cambios no nos gustan, deshaz los cambios de elements.html . Comprueba que no hay cambios pendientes.

    ```bash
    git diff --cached elements.html
    git reset elemnts.html
    git checkout -- elemnts.html
    git status
    ```
    
    ![image-20251030184741100](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184741100.png)
    
    ![image-20251030184751851](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184751851.png)

![image-20251030184805934](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184805934.png)

12. Muestra las diferencias entre dos ramas.

    ```bash
    git diff main..feature-content
    ```
    
    ![image-20251030184844086](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184844086.png)

![image-20251030184852334](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184852334.png)

![image-20251030184915258](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184915258.png)

![image-20251030184930680](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184930680.png)

13. Fusiona la rama "feature-content" con la rama principal (main). Muestra los logs del repositorio de una forma gráfica y completa

    ```bash
    git  merge feature-content
    git log --oneline --graph --all
    ```
    
    ![image-20251030184947060](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184947060.png)

![image-20251030184957047](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030184957047.png)

14. Crea una nueva rama llamada " hotfix " y en ella, corrige un error crítico en el archivo " index.html ". (Por ejemplo, añade el enlace a la nueva página about.html)

    ```bash
    git checkout -b hotflix
    git add .
    git commit -m "Añadido enlace a about.html en menu principal"
    ```

    ![image-20251030185016793](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185016793.png)

15. Fusiona la rama "hotfix" con la rama principal y verifica el historial de commits de forma que se vean todas las ramas gráficamente. ¿Borrarías la rama hotfix ? ¿En qué caso? ¿Cómo?

    ```bash
    git checkout main
    git merge hotflix
    git log --oneline --graph --all --decorate
    ```

    

![image-20251030185032006](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185032006.png)

![image-20251030185048405](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185048405.png)

Si la borraría porque la rama ya se fusionó con main y el error crítico está corregido. 

La borraria con:

```bash
git branch -d hotfix
```



16. Muestra el historial de cambios limitado a los últimos 3 commits

    ```bash
    git log --oneline -3
    ```

    

![image-20251030185104013](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185104013.png)

17. Etiqueta el commit actual como "v1.0" y muestra las etiquetas existentes.

    ```bash
    git tag v1.0
    git tag -l 
    ```

    

![image-20251030185134825](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185134825.png)

![image-20251030185153944](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185153944.png)





## Trabajo en remoto

1. Sube al remoto los ficheros de tu repositorio local.

   ```bash
   git remote add origin https://github.com/virginia044/forty.git
   git push -u origin main
   ```

   ![image-20251030185221439](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185221439.png)

![image-20251030185235232](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185235232.png)

2. En local, crea una rama 'feature-head'. Cambia el título en la sección head de index.html , borra los comentarios del head , o previos, también. Confirma y sube los cambios al remoto.

   ```bash
   git checkout -b feature-head
   git add .
   git commit -m "Modificado el head del index.html"
   git push -u origin feature-head
   ```

   ![image-20251030185254878](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185254878.png)

3. En remoto, crea una rama 'feature-articulo'. Duplica la página generic , nómbrala como articulo.html , y añade como contenido un artículo sobre Git. Confirma los cambios y realiza un commit. Muestra los commits del repositorio tal como se ven en GitHub.

   ![image-20251030185316874](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185316874.png)

   ![image-20251030185326467](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185326467.png)

   

   ![image-20251030185341643](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185341643.png)4.En el repositorio local examina los cambios. Actualiza el repositorio con el remoto. Fusiona en 'main' las dos ramas 'feature'. Crea la etiqueta 'v2.0'. Muestra los logs, commits, etiquetas y ramas actuales, en local y en remoto

   ```bash
   git fetch origin
   git checkout main
   git merge feature-head
   git merge origin/feature-articulo
   git tag v2.0
   git log --oneline --graph --all --decorate
   git tag -1
   git branch -a
   ```

   ![image-20251030185405896](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185405896.png)


![image-20251030130254244](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185418622.png)

![image-20251030185434744](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185434744.png)

![image-20251030185527031](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185527031.png)

![image-20251030185621814](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185621814.png)

![image-20251030185639454](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185639454.png)

5. En tu copia local, crea una rama nueva . En la rama nueva, cambia los enlaces de la página index.html para que apunten correctamente a la nueva página articulo.html . Confirma los cambios.

   ```bash
   git checkout -b rama-nueva
   git add add .
   git commit -m "Cambiar el enlace gereric.html por articulo.html en el menu"
   ```

   ![image-20251030185721491](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185721491.png)

![image-20251030185733102](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185733102.png)

6. Muestra los logs de forma que se vean las ramas en tu copia local.

   ```bash
   git log --oneline --graph --all --decorate
   ```

   ![image-20251030185748730](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185748730.png)

7.  Te gusta el resultado de los cambios. Incorpora los cambios de la rama nueva a la principal.

   ```bash
   git checkout main
   git merge rama-nueva
   ```

   ![image-20251030185813285](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185813285.png)

8. Sube los cambios al remoto borrando la rama nueva , si es necesario. Comprueba primero con un comando en local, las ramas que hay en el repositorio remoto.

   ```bash
   git branch -r
   git push origin main
   git branch -d rama-nueva
   ```

   ![image-20251030185825822](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185825822.png)

9.  Muestra en local los cambios en el archivo index.html entre la versión actual y la anterior.

   ```bash
   git show HEAD -- index.html
   git diff HEAD~1 HEAD -- index.html
   ```

   ![image-20251030185840221](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185840221.png)

![image-20251030185855118](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185855118.png)

10. En el repositorio en GitHub, navega hasta el archivo index.html y selecciona la opción "History"

    ![image-20251030185910844](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251030185910844.png)