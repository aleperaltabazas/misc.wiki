# Yet, Another Git Guide
Bienvenidos a la pseudo-guía, ELI5 (Explain Like I'm 5) de Git(Hub)!

Si no se ven bien las imágenes, click derecho -> abrir en una nueva pestaña

Primero lo primero, hay que bajarse Git (en caso que no sea obvio), que si no lo hicieron, pueden hacerlo desde [acá](https://git-scm.com/), se bajan el x32 o x64, según corresponda a su PC. Una vez que se bajó el ejecutable, lo ejecutan y voila, tienen Git en la PC.
Obviamente, eso es para Windows. Caso Linux, abrimos una terminal y escribimos `sudo apt-get install git` (y podemos tirar un `sudo apt-get update`, ya que estamos). En Mac... no sé, pero googlié y me apareció `brew install git`. Confío en que sea así.

## Clonando un repo

Queremos bajar/clonar un repositorio. Para eso, necesitamos dos cosas: una carpeta que (preferentemente) no tenga ningún _remote_ ya agregado, y un repositorio en GitHub. Un remote es una palabra linda para referirnos a un repositorio que, justamente, es remoto.
En fin, para trabajar con Git necesitamos una consola. Para abrirla desde Windows, hacemos click derecho en cualquier lado (que no sea archivo ni carpeta) estando parados dentro de la carpeta que queremos que contenga el repositorio. Entre la barra de opciones debería figurar una "Git Bash here". 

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

## Pará, pará, pará... Qué es un push y un pull?

Básicamente, un _push_ es subir un archivo al repo remoto, mientras que un _pull_ es actualizar el repo local. Así que, vamos por partes!

# El push

Ya sabemos cómo clonar un repositorio a la PC, pero ahora también queremos mostrarle al mundo lo que hacemos. Para eso, nos paramos **adentro** de la carpeta que se acaba de crear. Si se clonaron el repositorio anterior, tendrían que tener una carpeta llamada un-repo-copado.

**Nota: **A modo de ilustración, voy a mostrar como yo cargo un archivo al repo, así que si se clonan el repo, tendrían 2 archivos y no uno, como se ve en las imágenes. Para hacer de cuenta que estamos trabajando desde otra PC, el push lo voy a hacer desde otra carpeta (o sea, cloné dos veces el repo en mi PC).

Actualmente, el remote y el repo local están sincronizados, hay la misma cantidad de archivos y además estos archivos son **idénticos**. La ventaja de Git es que nos permite trabajar con código versionado. O sea, que puedo tener dos archivos con el mismo nombre, pero si tiene algunas líneas cambiadas localmente, el remoto y el local no estarían sincronizados. Además, podemos ver en GitHub el código anterior, caso que si se nos rompe todo podemos volver a una versión más antigua, donde todo todavía era lindo!

Volviendo! En principio, acá hay un solo archivo (el README), ¿pero qué pasa si queremos que tenga más archivos? Creamos el archivo que queremos, y después tenemos que subirlo. 

![](https://i.imgur.com/NAPQ7b3.png)

Ahora tenemos dos archivos, el README, que ya está en el remote, y el txt, que solo está en el local. Git funciona con un sistema de _commits_, así que para que Git sepa que tiene que subir los archivos, tenemos que hacer los commits. ¿Qué es un commit? A eso vamos. 

Abrimos la consola Bash de nuevo, y escribimos `git status`. La respuesta debería ser  

![](https://i.imgur.com/JCOB37c.png)

Que esté en rojo significa que Git actualmente no está _trackeando_ esos archivos, así que cuando yo commitee, esos archivos en rojo no van a ser incorporados al remoto.
Para añadir el archivo y que Git empiece a trackearlo, le decimos `git add untxtcopado.txt`. Si tiramos ahora un git status, debería aparecer.

![](https://i.imgur.com/f3x2O1K.png)

**Nota**: en el caso que estemos trabajando con varios archivos, con varios subdirectorios con sus archivos, estar agregando uno por uno es un poco tedioso y creería que toma tiempo. Por eso, recomiendo que usen `git add .`. Hay variantes como `git add --all`, o `git add *`. No me voy a meter en detalle sobre cada uno (pero cuando cursen SSOO van a entender por qué el . y el *), pueden usar el que quieran, yo recomiendo el .

Retomando; untxtcopado.txt ahora debería figurar en verde. El texto verde nos indica ahora que Git _sí_ está trackeando esos archivos, y están listos para ser commiteados. Y ahora sí, ¿qué es un commit? Bueno, el diccionario lo define como una transacción de cambios permanentes que no se puede deshacer. 

![](https://thumbs.gfycat.com/ImpureLikableArmadillo-size_restricted.gif)

Que no se puede deshacer
###### Nota: no sé si se puede deshacer o no, creería que no. Era solo para hacer este chiste.

Un commit es un conjunto de cambios que están listos para hacerse. Un commit puede incluir varias cosas, como agregar archivos, borrar, modificar, etc. La idea del commit es, una vez que terminaste de trabajar (o hiciste un trabajo significativo), tengas un punto, o una línea donde pararte para el futuro. Ya vamos a ver un poquito más adelante las ventajas que tienen los commits.
Para hacer un commit, tenemos que tener cambios hechos (o sea, al tirar git status tendría que aparecer al menos un (1) archivo en verde), y escribimos `git commit -m "tu mensaje". El mensaje debería contar un poco cuáles son los cambios que se están haciendo.

Ya tenemos un commit, ¡ya casi llegamos al push! Un push puede tener varios commits. Una buena práctica es commitear a medida que uno va trabajando, y hace un proceso significativo (agregar una nueva funcionalidad que ande). La ventaja de trabajar de esta manera es que si necesitás deshacer cambios, pero no todos, es más fácil volver a un commit en el cual las cosas andaban. 
Por ejemplo, hiciste 7 commits, y anda todo perfecto. Empezás a laburar de vuelta, y se te rompe todo. Como sabés que commiteaste, y tus cambios funcionando están guardados, decidís deshacer todos tus últimos cambios (`git reset`).
Ahora, si no hacías esos 7 commits, y trabajabas todo de una haciendo solo un commit, llegaste a desarrollar lo mismo funcionando, y de repente se te rompe. Si usas el reset, perdiste _todos_ tus cambios. Si no, tenés que volverte loco tratando de arreglar y/o borrar las cosas nuevas sin saber exactamente dónde, cómo y por qué rompe. Y te pones a putear porque tenés que hacer todo de vuelta.

Este último segmente fue un poco de catarsis, pero puede pasar, así que por eso se recomienda trabajar con commits pequeños.
Eeeeeen fin, para subir los commits, escribimos `git push origin HEAD`. Los dos parámetros del push son
*`origin`: el remoto a donde subir
*`HEAD`: la branch a cual subir.

![](https://i.imgur.com/Eb7BelJ.png)

Por cuestiones de simplicidad, no voy a explicar qué es una branch. Primero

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