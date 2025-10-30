# Repaso de Linux

## Capitulo 2 - Ficheros y directorios

Directorios mas importantes de un sistema Linux

**![image-20250925170312383](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250925170312383.png)**

## Comandos `pwd, ls, cd, mkdir`

## Ejercicio del capitulo 2

1. ¿En qué directorio se encuentran los ficheros de configuración del sistema?

   ```bash
   $ cd /etc 
   $ ls
   ```
   

![image-20250929162847282](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929162847282.png)

2. Para entrar en un sistema Linux hace falta 

​		a) nombre de usuario, contraseña y dirección IP, 

​		b) nombre de usuario y contraseña  

​		c) únicamente una contraseña..

3.  Muestra el contenido del directorio actual. 

```shell
$ pwd
```

![image-20250929163841653](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929163841653.png)

4. Muestra el contenido del directorio que está justo a un nivel superior. 

```bash
$ cd ..
pwd
```

![image-20250929165727464](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929165727464.png)

5.  ¿En qué día de la semana naciste?, utiliza la instrucción cal para averiguarlo.

```bash
sudo apt install ncal
cal 07 2004
```

![image-20250929170546193](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929170546193.png)

![image-20250929170558105](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929170558105.png)

6. Muestra los archivos del directorio /bin

   ```shell
   ls /usr/ bin
   ```

   ![image-20250929171608590](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20250929171608590.png)

7. Suponiendo que te encuentras en tu directorio personal (/home/nombre), muestra un listado del contenido de /usr/bin

   a) con una sola línea de comando, 

   b) moviéndote paso a paso por los directorios y 

   c) con dos líneas de comandos.

8. Muestra todos los archivos que hay en /etc y todos los que hay dentro de cada subdirectorio, de forma recursiva (con un solo comando).

   ```bash
   $ls -R/etc/
   ```


![image-20251002164717947](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251002164717947.png)

9.  Muestra todos los archivos del directorio /usr/X11R6/bin ordenados por tamaño (de mayor a menor). Sólo debe aparecer el nombre de cada fichero, sin ninguna otra información adicional.

   ```
   
   ```

10. Muestra todos los archivos del directorio /etc ordenados por tamaño (de mayor a menor) junto con el resto de características, es decir, permisos, tamaño, fechas de la última modificación, etc. El tamaño de cada fichero debe aparecer en un formato “legible”, o sea, expresado en Kb, Mb, etc.

```bash
ls -slh /etc
```

![image-20251006160234414](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006160234414.png)



11. Muestra todos los archivos del directorio /bin ordenados por tamaño (de menor a mayor). Sólo debe aparecer el tamaño y el nombre de cada fichero, sin ninguna otra información adicional. El tamaño de cada fichero debe aparecer en un formato “legible”, o sea, expresado en Kb, Mb, etc.

    ```bash
    ls -Sshr /bin
    ```

    

![image-20251006162147589](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006162147589.png)

12.  Muestra el contenido del directorio raíz utilizando como argumento de ls una ruta absoluta.

    ```bash
    ls /
    ```

    ![image-20251006163101533](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006163101533.png)

13. Muestra el contenido del directorio raíz utilizando como argumento de ls una ruta relativa. Suponemos que el directorio actual es /home/elena/documentos.

    ```bash
    ls ../ ../..
    ```

    ![image-20251006163745029](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006163745029.png)

14.  Crea el directorio gastos dentro del directorio personal.

    ```bash
    mkdir gastos
    ```

    ![image-20251006164100544](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006164100544.png)

15. ¿Qué sucede si se intenta crear un directorio dentro de /etc?

    ```
    
    ```

16. Muestra el contenido del fichero /etc/fstab

    ```bash
    cat /etc/fstab
    ```

    ![image-20251006165145972](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006165145972.png)

17.  Muestra las 10 primeras líneas del fichero /etc/bash.bashrc

    ```bash
    head /etc/bash.bashrc
    ```

    ![image-20251006171508313](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006171508313.png)

18.  Crea la siguiente estructura de directorios dentro del directorio de trabajo personal

    ```bash
    mkdir multimedia
    cd multimedia
    mkdir musica imagenes video presentaciones 
    cd imagenes
    mkdir personales otras
    ```

    ![image-20251006172503048](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251006172503048.png)

19.  Crea un fichero vacío dentro del directorio musica, con nombre estilos_favoritos.txt

```bash
$ cd
$touch estilos_favoritos.txt
```

![image-20251029184619012](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029184619012.png)



## Capítulo 3 - Ficheros y directorios (Parte 2)

2. Muestra todos los archivos del directorio /usr/bin que empiecen por la letra j

```bash
$ ls /usr/bin/j*
```

![image-20251029195449723](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029195449723.png)

3. Muestra los archivos que empiecen por k y tengan una a en la tercera posición, dentro del directorio /usr/bin.

```bash
$ ls /usr/bin/k?a*
```

![image-20251029200916662](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029200916662.png)



4. Muestra los archivos del directorio /bin que terminen en n

   ```bash
   ls /bin/*n
   ```

   

![image-20251029202104790](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029202104790.png)

5. Muestra todos los archivos que hay en /etc y todos los que hay dentro de cada subdirectorio, de forma recursiva. 

```bash
$ ls -R /etc
```

![image-20251029202850014](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029202850014.png)



10. Borra el directorio multimedia/imagenes/otras. El sistema debe pedir al usuario que confirme el borrado.

```bash
rm -Ri multimedia/imagenes/otras
```

![image-20251029211404340](C:\Users\2dawv13\AppData\Roaming\Typora\typora-user-images\image-20251029211404340.png)
