# CURSO DE GIT HUB

## 1. Instalacion de Git
Lo primero instalamos git desde la pagina oficial: https://git-scm.com/downloads 

Si queremos comprobar que se hayan instalado con estos comandos nos damos cuenta
```bash
git
git --help
git -h
git --version
git -v
```

![alt text](image.png)

## 2. Creamos Carpeta

Creamos una carpeta desde la terminal con el comando: 
```bash
mkdir "nombre_de_la_carpeta"
```
![alt text](image-1.png)

y entramos a esa carpeta con el comando: **cd** 

## 3. Empezamos a configurar Git

Abrimos nuestra carpeta creada en **Visual Studio Code**

Ahora empezaremos a configurar de manera global en nuestro equipo es decir no es algo concreto para un proyecto

```bash
 git config --global user.name "Thiago"
 git config --global user.email "thiago12345677@xxxx.com"
```

Con estos comandos configuramos el nombre del usuario y correo

## 4. Creamos nuestro primer fichero para empezar a entender el manejo del control de versiones 

Lo podemos crear desde la terminal asi:
```bash
touch "nombre_del_fichero"
```
Ahora en la carpeta donde queremos inicializar el contexto de git ponemos 
```bash
git init
```
![alt text](image-2.png)
En nuestra carpeta podremos ver que se creo una carpéta **.git** oculta
![alt text](image-3.png)


## 5. Ramas en Git

Cuando ejecutamos el comando anterior nos ubica en la rama **master**

con este comando le cambiamos el nombre a la rama que en este caso se suelo utilizar ahora como **main**

```bash
git branch -m main
```
## 6. Git add y git commit

Para verifical el estado de git en nuestro proyecto se usa esta comando:

```bash
git status
```

![alt text](image-5.png)

Esto nos dice que estos ficheros estan pero no estan guardados no tienen una fotografia hecha 

Y podemos observar que nos dice que no tenemos **commits** 

##  Vamos a crear la primera fotografia de nuestro fichero con el add 

Con este comando creamos la fotografia que quiere decir el guardado y volvemos a verificar el estado: 

```bash
git add hellogit.py
git status
```

![alt text](image-6.png)

## Ahora utilizaremos el commit 

que si ponemos en nuestra terminal

```bash
git commit
```
Nos va abrir otra terminal que nos dice que no le podemos hacer una fotografia al proyecto en este estado si9 no le metemos un comentario 

![alt text](image-7.png)

Entonces volvemos y vamos a volver a usar el comando anterior pero esta vez poniendole un nombre a ese **commit** de esta manera:

```bash
git commit -m "nombre-del-commit"
```
y volvemos a usar el status para verificar ahora 

![alt text](image-8.png)

como podemos ver ya no aparece el **No commits yet** porque ya hicimos el proceso 

## 7 Vamos a ver donde quedo guardado nuestra fotografia del proyecto con Git log

vamos a la terminal ponemos y ponemos:

```bash
git log
```
![alt text](image-9.png)

Y como podemos observar nos va dar la informacion del commit que guardamos

## 8 Ahora creamos otro fichero y volvemos a crear la fotografia y commitear 

Vamos a hacer el mismo procedimiento 

![alt text](image-10.png)

Ahora ya tenbiendo esto podemos ver lo que estaba en los archivos y si cambio algo en el fichero y le doy loq me va aparecer esto que quiere decir que esta desactualizado y si quieres hacer una foto de esto 

![alt text](image-11.png)
y le damos loq 

![alt text](image-12.png) como observamos aqui

## 9 Git checkout y get resert

Ahora si depronto hacemos un cambio y queremos volver pq no nos ha gustado algo 

![alt text](image-13.png)

con este comando
```bash
git checkout git2.py 
```
Y este hace que nuestroi archivo vuelva a como lo teniamos antes de esta manera 

![alt text](image-14.png)
Esto pasa porque no llegue a guardar el cambio hecho


y ahora con el git reset 

```bash
git reset
```
que se utiliza para volver para atras en la ultima fotografia 

con este comando podemos ver las rams creadas de una mejor forma 

```bash
git log --graph --pretty=oneline
```

![alt text](image-15.png)


## 10. Git  Alias

con este comando podemos ver el alias que creamos de nuestra configuracion

```bash
git config --global alias.tree "log --graph --pretty=oneline"
```
![alt text](image-16.png)



## 11. Git Tag

Con este comando empezamos a crear versiones de nuestros ficheros 

```bash
 git tag -a v1.0 -m "Primera version"
```

![alt text](image-17.png)


## 12. Git branch y git switch

Como ya sabemos el git branch se utiliza para moverse por las ramas en este caso vamos a crear una rama sin movernos a ella utilizando este comando 

```bash
 git branch feature

```
y se utiliza el git switch para cambiarme a esa rama de esta manera
```bash
 git switch feature

```
![alt text](image-18.png)


## 13. git stash 

Quwe se utiliza para guaradr cambios sin necesidad de agregarle un commit 
```bash
 git stash
```
para ver la lista de lo que hemos guardado se hace de esta manera 

```bash
 git stash list
```


![alt text](image-19.png)

```bash
 git stash pop
```
como vemos aqui estamos eliminando la caja que creamos anteriormente y nos va decir que el archivo no ha sido guardado


## 14. git remote

que es lo que utilizamos para que un archivo se muestre en el git hub 

lo primero es abrir el git bash desde la carpeta con el git bash here
![alt text](image-21.png) 

se nos abre nuestra terminal y empezamos hacer nuestro proceso que nos indica en git hub 
![alt text](image-22.png)
```bash
git init 
git add README.md 
git commit -m "primer commit" 
git branch -M main 
git remote add origin https://github.com/thiagxrg/CursoGit.git
 git push -u origin main
```
el link es el repositorio donde vamos a guaradr nuestro archivo 


![alt text](image-20.png)

