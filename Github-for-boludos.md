# Hola  
Ya saben para que es esto, así que para que gastarme en introducciones.

Si no se ven bien las imágenes, click derecho -> abrir en una nueva pestaña

Primero lo primero, hay que bajarse Git (en caso que no sea obvio), que si no lo hicieron, pueden hacerlo desde [acá](https://git-scm.com/), se bajan el x32 o x64, según corresponda a su PC. Una vez que se bajó el ejecutable, lo ejecutan y voila, tienen Git en la PC.

## Quiero ser groso y tener mil repos en mi PC

Todos queremos.

Queremos bajar/clonar un repositorio. Para eso, necesitamos dos cosas: una carpeta que (preferentemente) no tenga ningún remote ya agregado, y un repositorio en GitHub. Para lo primero, hacemos click derecho en cualquier lado (que no sea archivo ni carpeta), estando parados dentro de la carpeta que queremos que contenga el repositorio. Entre la barra de opciones debería figurar una "Git Bash here". 

![](http://i.imgur.com/CpzdY3s.png)

Al hacer click en ella, se abre una consola que recibe los comandos de Git. Para ver qué comandos hay disponibles se puede hacer `git --help` y chusmear todo, pero lo importante ahora es ver los repositorios. Para eso, escribimos `git remote -v`, que nos indica toooooodooooooos los remotes que hay en esa carpeta (o nada, si no hay ninguno). ¿Por qué no quiero que haya ningún remote en esta carpeta? Ni idea, pero varias veces se me rompió todo por tener varios repos y me tomaba varios origins y masters, así que mejor no tener ningún repo clavado en esta carpeta. Pero supongamos que hacemos git remote -v y nos marca uno o más repositorios, ¿cómo los eliminamos? Fácil, vemos los nombres que muestra y ponemos `git remote remove <nombreDelRepositorio>`.  
Cabe aclarar que los <> no van.

Ahora viene la segunda parte. Ya tenemos la carpeta sin repositorios, necesitamos el repo de GitHub. Para eso hice [este repo de ejemplo](https://github.com/aleperaltabazas/un-repo-copado) para que puedan testear sin romper nada importante. Entonces, tenemos todo, el repositorio en GitHub, y la carpeta donde clonar el repo, ¿qué sigue? Clonarlo!

Para eso volvemos al Bash y hacemos `git clone <urlDelRepo>`  
_Cabe aclarar que los <> no van._

**Nota:** para pegar en la consola Bash, contrario a creencia popular, no es ctrl+v, sino shift+ins

Si todo va bien, debería aparecer algo así:

![](http://i.imgur.com/p2QBD9O.png)

Ahora, si se meten en la carpeta que se acaba de crear y chequean con git remote -v, debería aparecer
> origin  https://github.com/aleperaltabazas/un-repo-copado (fetch)  
> origin  https://github.com/aleperaltabazas/un-repo-copado (push)

Eso significa que el repositorio está configurado piola y cuando hagan un pull y push va a ir a ese repo.

## Che boludo, hasta acá todo piola, pero quiero subir lo que hago

Bueno no me grites, che.

Ya sabemos cómo clonar un repositorio a la PC, pero ahora también queremos mostrarle al mundo lo que hacemos. Para eso, nos paramos **adentro** de la carpeta que se acaba de crear. Si se clonaron el repositorio anterior, tendrían que tener una carpeta llamada un-repo-copado.

![](http://i.imgur.com/R3di2X6.png)

Esta carpeta tiene todos los archivos que están cargados en el repositorio en GitHub. O sea que si hay un solo archivo, su carpeta va a tener un solo archivo. Pero si alguien sube 33 archivos, entonces cuando lo bajen van a tener 34!

![](http://i.imgur.com/VtUHBWe.png)  
En principio, acá hay un solo archivo, ¿pero qué pasa si queremos que tenga más archivos? Creamos el archivo que queremos, y después tenemos que subirlo. 

![](http://i.imgur.com/6NQiDB9.png)

Ahora tenemos dos archivos, uno original del repositorio, y el nuestro que agregamos recién. Hasta acá, está todo, pero lamentablemente, GitHub no es piola y no te lo actualiza automáticamente, así que lo tenemos que hacer manual. Entonces, abrimos la consola Bash de nuevo, y escribimos `git status`. La respuesta debería ser  
> On branch master  
> Your branch is up-to-date with 'origin/master'.  
>  
> Untracked files:  
>   (use "git add <file>..." to include in what will be committed)  
>  
>         untxtcopado.txt  
>  
> nothing added to commit but untracked files present (use "git add" to track)

Importante: es necesario que nuestro branch está al día con el repositorio original, porque puede traer problemas, pero no tenemos que preocuparnos de eso por ahora. Lo importante acá, es que nos está diciendo que untxtcopado.txt (que debería aparecer en rojo), no está en el repositorio de GitHub, y que tampoco lo estamos subiendo! Para subirlo, escribimos `git add untxtcopado.txt`. Si chequeamos con git status, ahora debería aparecer  
> On branch master  
> Your branch is up-to-date with 'origin/master'.  
>  
> Changes to be committed:  
>   (use "git reset HEAD <file>..." to unstage)  
>  
>         new file:   untxtcopado.txt

**Nota:** lo más probable es que tengamos que trabajar con más de un archivo, y si tenemos que estar haciendo `git add unArchivo` por cada archivo, nos volvemos locos. No solo es tedioso, es poco práctico. Para eso, Git en toda su gloria™, nos trae

`git add .`

Esto lo que hace, es agregar toooooooooooooodooooooooooos los archivos del repositorio local al commit, con una sola línea. Está genial.

Retomando; untxtcopado.txt ahora debería figurar en verde. Esto nos indica que untxtcopado.txt está listo para _committearse_ (o sea, subirlo). Lo queremos subir, así que le ponemos en el Bash `git commit -m "<tuMensaje>"`. **Cabe aclarar que los <> no van**. En tuMensaje, escribís los cambios que hiciste, o lo que sea que estés agregando al repo en GitHub. Por ejemplo, yo ahora escribo 
`$ git commit -m "agrego un txt muy copado"`  
Y me responde  
> [master 774fba0] agrego un txt muy copado
>  1 file changed, 1 insertion(+)
>  create mode 100644 untxtcopado.txt

Ya tenemos todo listo... ¿no? Casi! Nomás ponemos `git push origin HEAD`

> Counting objects: 3, done.  
> Delta compression using up to 2 threads.  
> Compressing objects: 100% (2/2), done.  
> Writing objects: 100% (3/3), 318 bytes | 106.00 KiB/s, done.  
> Total 3 (delta 0), reused 0 (delta 0)  
> To https://github.com/aleperaltabazas/un-repo-copado  
>    05d368e..774fba0  HEAD -> master

![](http://i.imgur.com/GiglD33.png)  
El repositorio antes del push

![](http://i.imgur.com/PyA6lr6.png)  
El repositorio después del push

Listo el pollo, pelada la gallina. Pero hace falta aclarar una cosa. Si todos pueden pushear cuando pinta y subir sus cambios y archivos, ¿qué me asegura que mi PC esté al día? Hace un rato dije que alguien puede crear un repositorio, otro lo puede clonar y un tercero subir archivos. ¿Qué pasa con el que lo clonó antes de que un tercero subiera sus archivos? Está desfasado en el tiempo, y si quiere subir sus cosas, le va a traer problemas. Para eso existe `git pull`, que sincroniza tu repositorio local con la última versión de todo lo que está en GitHub. **Siempre es conveniente hacer un pull antes de trabajar**, así nos aseguramos que no haya conflictos.

Si quieren cópense y suban archivos al repo ese. O no. No soy su quién para decirles qué hacer.

## Quiero hacer mi propio repositorio con mujerzuelas y juegos de azar

Me gusta como pensás.

Bien, hasta acá vimos cómo trabajar con repositorios que nos ~robamos~ invitaron a colaborar. Pero también podemos tener ambición y crear repositorios nuestros, propios. Nos vamos a la[página principal de GitHub](https://github.com/) y clickeamos en New Repository. Le ponemos un nombre piola a nuestro repo (algo como "un repo copado"), si queremos le ponemos una descripción, configuramos la privacidad (**nota:** por default, es todo público, pero podés [pedir acá](https://education.github.com/pack) tu GitHub para estudiantes que te da repositorios privados hasta 2 años). 

Pará! Todavía no hagas click en Create repository! Si te fijás, un poquito más arriba dice junto a un checkbox  
> Initialize this repository with a README  
> This will let you immediately clone the repository to your computer. Skip this step if you’re importing an existing repository.

Si pensás que sos groso con Git, tildala y cloná el repositorio en tu PC directamente (ya a esta altura deberías estar _re_ canchero, eh). Si no, dejala destildada y crealo. Te van a aparecer 4 setups diferentes. El que queremos nosotros es el segundo. 

![](http://i.imgur.com/CHrG5r1.png)

Creamos una carpeta nueva en algún lugar, y empezamos a copiar las líneas en la consola Bash en esa carpeta. Y listo, ahora esa carpeta es nuestro local del repositorio que recién creamos.

¿Qué diferencia tiene entre hacerlo de la primer manera que de la segunda? De la primer forma, vos estás bajando el repositorio en una carpeta nueva que va a tener el mismo nombre. En cambio, de la segunda forma vos estás creando un repositorio local para después subirlo, por lo que la carpeta va a tener el nombre que le hayas dado. Por esto, la segunda forma resulta más conveniente si ya tenés cosas ya trabajadas, cosa que creás el repo local y después se sube todo, mientras que de la otra manera te creás una nueva carpeta y te ahorras un par de clicks, además dejando la carpeta esa para el proyecto.

¿Y qué puedo hacer con este repo que me acabo de hacer? Lo que quieras. Si querés, podes invitar a gente a colaborar con tu proyecto. Para eso, vas al repositorio que creaste -> click en settings -> click en collaborators en la barra a la izquierda. Para agregar a tus ~amigos~ colegas, tenés que invitarlos por usuario. Y ellos tienen que aceptar. Si no se quieren mutamente, no van a poder trabajar juntos

## Eso fue todo

Creo.

Espero que no me haya faltado nada.

En realidad me faltaron bocha de cosas. Yo no se un joraca de Git, nomás les comparto lo que aprendí entre romper, borrar y hacer lo que **no** había que hacer. Si tienen dudas siempre pueden consultar [la guía de Fede](https://github.com/fedescarpa/example/wiki), que probablemente esté mejor que la mía. Nomás quería dejarles esto que aprendí yo de Git.