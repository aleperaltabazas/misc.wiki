# Hola!
Bienvenidos a la pseudo-guía, ELI5 (Explain Like I'm 5) de GitHub!
Also, la guía es para Windows, así que si tienen Mac, sorry; si tienen Linux, probablemente sepan más de Git que yo!

Si no se ven bien las imágenes, click derecho -> abrir en una nueva pestaña

Primero lo primero, hay que bajarse Git (en caso que no sea obvio), que si no lo hicieron, pueden hacerlo desde [acá](https://git-scm.com/), se bajan el x32 o x64, según corresponda a su PC. Una vez que se bajó el ejecutable, lo ejecutan y voila, tienen Git en la PC.

Repositorio = repo porque paja escribir todo.

## Clonando un repo

Queremos bajar/clonar un repositorio. Para eso, necesitamos dos cosas: una carpeta que (preferentemente) no tenga ningún _remote_ ya agregado, y un repositorio en GitHub. Un remote es una palabra linda para referirnos a un repositorio que no está localizado en nuestra PC, donde se guarde el código. 
Volviendo, para lo primero, hacemos click derecho en cualquier lado (que no sea archivo ni carpeta) estando parados dentro de la carpeta que queremos que contenga el repositorio. Entre la barra de opciones debería figurar una "Git Bash here". 

![](https://i.imgur.com/SdNglB2.png)

esto nos abre una consola, la consola _Bash_, que recibe los comandos de Git. Para ver qué comandos hay disponibles se puede hacer `git --help` y chusmear todo, pero lo importante ahora es ver los repositorios. Para eso, escribimos `git remote -v`, que nos indica toooooooooooooodos los remotes que hay en esa carpeta (o nada, si no hay ninguno). ¿Por qué no quiero que haya ningún remote en esta carpeta? Por ahora, para mantener las cosas simples. De mi experiencia personal, se me rompieron las cosas varias veces por tener varios remotes. Si probamos el comando anterior, deberíamos ver algo así:

![](https://i.imgur.com/15IWpGp.png)

Qué pasa si no aparece esto, y tenemos un remote en esta carpeta? `git remote remove nombreDelRepositorio`.  

Ahora viene la segunda parte. Ya tenemos la carpeta sin repositorios, necesitamos el repo de GitHub, se podría decir que necesitamos [un repo copado](https://github.com/aleperaltabazas/un-repo-copado) para clonar. Para eso volvemos al Bash y hacemos `git clone <urlDelRepo>`  

**Nota:** para pegar en la consola Bash, contrario a creencia popular, no es ctrl+v, sino shift+ins.

Si todo va bien, debería aparecer algo así:

![](https://i.imgur.com/Y0e740b.png)

Ahora, si se meten en la carpeta que se acaba de crear y chequean con git remote -v, debería aparecer
> origin  https://github.com/aleperaltabazas/un-repo-copado (fetch)  
> origin  https://github.com/aleperaltabazas/un-repo-copado (push)

Eso significa que el repositorio está configurado piola y cuando hagan un pull y push va a ir a ese repo.

## Pará, pará, pará... Qué mierda es un push y un pull?

Básicamente, un _push_ es subir un archivo al repo remoto, mientras que un pull es actualizar el repo local. Así que, vamos por partes!

# El push

Ya sabemos cómo clonar un repositorio a la PC, pero ahora también queremos mostrarle al mundo lo que hacemos. Para eso, nos paramos **adentro** de la carpeta que se acaba de crear. Si se clonaron el repositorio anterior, tendrían que tener una carpeta llamada un-repo-copado.

**Nota: **A modo de ilustración, voy a mostrar como yo cargo un archivo al repo, así que si se clonan el repo, tendrían 2 archivos y no uno, como se ve en las imágenes. Para hacer de cuenta que estamos trabajando desde otra PC, el push lo voy a hacer desde otra carpeta (o sea, cloné dos veces el repo en mi PC).

Actualmente, el remote y el repo local están sincronizados, hay la misma cantidad de archivos y además estos archivos son **idénticos**. La ventaja de Git es que nos permite trabajar con código versionado. O sea, que puedo tener dos archivos con el mismo nombre, pero si tiene algunas líneas cambiadas localmente, el remoto y el local no estarían sincronizados. Además, podemos ver en GitHub el código anterior, caso que si se nos rompe todo podemos volver a una versión más antigua, donde todo todavía era lindo!

Volviendo! En principio, acá hay un solo archivo (el README), ¿pero qué pasa si queremos que tenga más archivos? Creamos el archivo que queremos, y después tenemos que subirlo. 

![](https://i.imgur.com/NAPQ7b3.png)

Ahora tenemos dos archivos, el README ya está en el remote, mientras que el txt no. Hasta acá, está todo, pero lamentablemente, GitHub no es piola y no te lo actualiza automáticamente, así que lo tenemos que hacer manual. Entonces, abrimos la consola Bash de nuevo, y escribimos `git status`. La respuesta debería ser  

![](https://i.imgur.com/JCOB37c.png)

Importante: es necesario que nuestro branch está al día con el repositorio original, porque puede traer problemas, pero no tenemos que preocuparnos de eso por ahora. Lo importante acá, es que nos está diciendo que untxtcopado.txt (que debería aparecer en rojo), no está en el repositorio de GitHub, y que tampoco lo estamos subiendo! Para subirlo, escribimos `git add untxtcopado.txt`. Si chequeamos con git status, ahora debería aparecer  

![](https://i.imgur.com/f3x2O1K.png)

**Nota:** lo más probable es que tengamos que trabajar con más de un archivo, y si tenemos que estar haciendo `git add unArchivo` por cada archivo, nos volvemos locos. No solo es una paja, es poco práctico. Para eso, Git en toda su gloria™, nos trae

`git add .`

Esto lo que hace, es agregar toooooooooooooodooooooooooos los archivos del repositorio local al commit, con una sola línea. Está genial.

Retomando; untxtcopado.txt ahora debería figurar en verde. Esto nos indica que untxtcopado.txt está listo para _committearse_ (o sea, subirlo). Lo queremos subir, así que le ponemos en el Bash `git commit -m "tuMensaje"`. En tuMensaje, escribís los cambios que hiciste, o lo que sea que estés agregando al repo en GitHub. Una vez que commiteamos, tenemos que hacer el _push_ `git push origin HEAD`

![](https://i.imgur.com/Eb7BelJ.png)

# El pull

Si quieren cópense y suban archivos al repo ese. O no. No soy su quién para decirles qué hacer.

### asd hasta acá llegué

## Quiero hacer mi propio repositorio con mujerzuelas y juegos de azar

Me gusta como pensás.

Bien, hasta acá vimos cómo trabajar con repositorios que nos ~robamos~ invitaron a colaborar. Pero también podemos tener ambición y crear repositorios nuestros, propios. Nos vamos a la[página principal de GitHub](https://github.com/) y clickeamos en New Repository. Le ponemos un nombre piola a nuestro repo (algo como "un repo copado"), si queremos le ponemos una descripción, configuramos la privacidad (**nota:** por default, es todo público, pero podés [pedir acá](https://education.github.com/pack) tu GitHub para estudiantes que te da repositorios privados hasta 2 años). 

Pará! Todavía no hagas click en Create repository! Si te fijás, un poquito más arriba dice junto a un checkbox  
> Initialize this repository with a README  
> This will let you immediately clone the repository to your computer. Skip this step if you’re importing an existing repository.

Si pensás que sos groso con Git, tildala y cloná el repositorio en tu PC directamente (ya a esta altura deberías estar _re_ canchero, eh). Si no, dejala destildada y crealo. Te van a aparecer 4 setups diferentes. El que queremos nosotros es el segundo. 

Creamos una carpeta nueva en algún lugar, y empezamos a copiar las líneas en la consola Bash en esa carpeta. Y listo, ahora esa carpeta es nuestro local del repositorio que recién creamos.

¿Qué diferencia tiene entre hacerlo de la primer manera que de la segunda? De la primer forma, vos estás bajando el repositorio en una carpeta nueva que va a tener el mismo nombre. En cambio, de la segunda forma vos estás creando un repositorio local para después subirlo, por lo que la carpeta va a tener el nombre que le hayas dado. Por esto, la segunda forma resulta más conveniente si ya tenés cosas ya trabajadas, cosa que creás el repo local y después se sube todo, mientras que de la otra manera te creás una nueva carpeta y te ahorras un par de clicks, además dejando la carpeta esa para el proyecto.

¿Y qué puedo hacer con este repo que me acabo de hacer? Lo que quieras. Si querés, podes invitar a gente a colaborar con tu proyecto. Para eso, vas al repositorio que creaste -> click en settings -> click en collaborators en la barra a la izquierda. Para agregar a tus ~amigos~ colegas, tenés que invitarlos por usuario. Y ellos tienen que aceptar. Si no se quieren mutamente, no van a poder trabajar juntos

## Eso fue todo

Creo.

Espero que no me haya faltado nada.

En realidad me faltaron bocha de cosas. Yo no se un joraca de Git, nomás les comparto lo que aprendí entre romper, borrar y hacer lo que **no** había que hacer. Si tienen dudas siempre pueden consultar [la guía de Fede](https://github.com/fedescarpa/example/wiki), que probablemente esté mejor que la mía. Nomás quería dejarles esto que aprendí yo de Git.