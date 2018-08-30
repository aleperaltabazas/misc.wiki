# Yet, Another Git Guide
Bienvenidos a la pseudo-guía, ELI5 (Explain Like I'm 5) de Git(Hub)!

Primero lo primero, hay que bajarse Git (en caso que no sea obvio), que si no lo hicieron, pueden hacerlo desde [acá](https://git-scm.com/), se bajan el x32 o x64, según corresponda a su PC. Una vez que se bajó el ejecutable, lo ejecutan y voila, tienen Git en la PC.
Obviamente, eso es para Windows. Caso Linux, abrimos una terminal y escribimos `sudo apt-get install git` (y podemos tirar un `sudo apt-get update`, ya que estamos). En Mac... no sé, pero busqué en google y me apareció `brew install git`. Confío en que sea así.

## Índice
1. [Cómo clonar un repo](#clonar_repo) 
   1. [El push](#push)
   2. [El pull](#pull)
      1. [El merge](#merge)
2. [Cómo crear un repo](#crear_repo)
3. [Referencias](#referencias)

# <a name="clonar_repo"></a>Clonando un repo

Queremos clonar un repositorio. Para eso, necesitamos dos cosas: una carpeta que (preferentemente) no tenga ningún _remote_ ya agregado, y un repositorio en GitHub. Un remote es una palabra linda para referirnos a un repositorio que, justamente, es remoto.
En fin, para trabajar con Git necesitamos una consola. Para abrirla desde Windows, hacemos click derecho en cualquier lado (que no sea archivo ni carpeta) estando parados dentro de la carpeta que queremos que contenga el repositorio. Entre la barra de opciones debería figurar una "Git Bash here". 

![](https://i.imgur.com/SdNglB2.png)

esto nos abre una consola, la consola _Bash_, que recibe los comandos Bash<sup>[1](#ref1)</sup>, y, por consecuencia, de Git. Para ver qué comandos hay disponibles se puede hacer `git --help` y chusmear todo, pero lo importante ahora es ver los repositorios. Para eso, escribimos `git remote -v`, que nos indica toooooooooooooodos los remotes que hay en esa carpeta (o nada, si no hay ninguno). ¿Por qué no quiero que haya ningún remote en esta carpeta? Por ahora, para mantener las cosas simples. De mi experiencia personal, se me rompieron las cosas varias veces por tener varios remotes. Si probamos el comando anterior, deberíamos ver algo así:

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

## ¿Qué es un pull y push?

Básicamente, un _push_ es actualizar el repo remoto, mientras que un _pull_ es actualizar el repo local. Así que, vamos por partes!

### <a name="push"></a>El push

Ya sabemos cómo clonar un repositorio a la PC, pero ahora también queremos mostrarle al mundo lo que hacemos. Para eso, nos paramos **adentro** de la carpeta que se acaba de crear. Si se clonaron el repositorio anterior, tendrían que tener una carpeta llamada un-repo-copado.

**Nota: ** a modo ilustratico, voy a mostrar como cargo un archivo al repo, así que si se clonan el repo, tendrían 2 archivos y no uno, como se ve en las imágenes. Para hacer de cuenta que estamos trabajando desde otra PC, el push lo voy a hacer desde otra carpeta (o sea, cloné dos veces el repo en mi PC).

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

Que no se puede deshacer

![](https://thumbs.gfycat.com/ImpureLikableArmadillo-size_restricted.gif)

###### Nota: no sé si se puede deshacer o no, creería que no. Era solo para hacer este chiste.

Un commit es un conjunto de cambios que están listos para hacerse. Un commit puede incluir varias cosas, como agregar archivos, borrar, modificar, etc. La idea del commit es, una vez que terminaste de trabajar (o hiciste un trabajo significativo), tengas un punto, o una línea donde pararte para el futuro. Ya vamos a ver un poquito más adelante las ventajas que tienen los commits.
Para hacer un commit, tenemos que tener cambios hechos (o sea, al tirar git status tendría que aparecer al menos un (1) archivo en verde), y escribimos `git commit -m "tu mensaje". El mensaje debería contar un poco cuáles son los cambios que se están haciendo.

Ya tenemos un commit, ¡ya casi llegamos al push! Un push puede tener varios commits. Una buena práctica es commitear a medida que uno va trabajando, y hace un proceso significativo (agregar una nueva funcionalidad que ande). La ventaja de trabajar de esta manera es que si necesitás deshacer cambios, pero no todos, es más fácil volver a un commit en el cual las cosas andaban. 
Por ejemplo, hiciste 7 commits, y anda todo perfecto. Empezás a laburar de vuelta, y se te rompe todo. Como sabés que commiteaste, y tus cambios funcionando están guardados, decidís deshacer todos tus últimos cambios (`git reset`).
Ahora, si no hacías esos 7 commits, y trabajabas todo de una haciendo solo un commit, llegaste a desarrollar lo mismo funcionando, y de repente se te rompe. Si usas el reset, perdiste _todos_ tus cambios. Si no, tenés que volverte loco tratando de arreglar y/o borrar las cosas nuevas sin saber exactamente dónde, cómo y por qué rompe. Y te pones a putear porque tenés que hacer todo de vuelta.

Este último segmente fue un poco de catarsis, pero puede pasar, así que por eso se recomienda trabajar con commits pequeños.
Eeeeeen fin, para subir los commits, escribimos `git push origin HEAD`. Los dos parámetros del push son
 * `origin`: el remoto a donde subir
 * `HEAD`: la branch<sup>[2](#ref2)</sup> a cual subir.

![](https://i.imgur.com/Eb7BelJ.png)

### <a name="pull"></a>El pull

No sé si lo dije previamente, pero Git es una herramienta para compartir código versionado. Y como compartimos el código, varias personas pueden tocar un repo en distintos momentos. Además, el repo local no se actualiza automáticamente, hay que hacerlo manualmente. Si esto es bueno o no es discutible, pero lo importante acá es que tenemos que actualizar el repo local para seguir trabajando sin problemas.
Para ello, usamos el comando `git pull`, que actualiza el repo local con los cambios hechos en el repo remoto.

![](https://i.imgur.com/PNwkovK.png)

Ya está, así de simple. ¿Qué, esperaban algo más? Ah, bueno sí, pueden pasar cosas feas con el pull...

#### <a name="merge"></a>El merge

Citando lo que dije antes "...lo importante acá es que **tenemos que actualizar el repo local para seguir trabajando sin problemas**". Hago énfasis en esa frase para referirme a la siguiente situación.
Trabajaste, hiciste varios commits, y ya terminaste por hoy así que decís "uy, que bueno che, ahora solo pusheo y a otra". Pero te olvidaste de pullear, y cuando hacés push, git te dice

```
$ git push origin HEAD
To https://github.com/aleperaltabazas/un-repo-copado
 ! [rejected]        HEAD -> master (fetch first)
error: failed to push some refs to 'https://github.com/aleperaltabazas/un-repo-copado'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

"Ah, claro, me olvidé de pullear", decís. Bueno, entonces tirás un `gt pull`, no big deal. 

Estamos en presencia de un merge.

Acá pueden pasar dos cosas. La menos mala, no tocaste ninguno de los archivos modificados del remoto (o sea, hay dos archivos A y B, vos trabajaste en el archivo A, alguien modificó el archivo B y ahora tenés que pullear esos cambios), entonces Git solo te va a pedir que pongas un mensaje justificando el merge (es un commit más). 
La mala de verdad, los tocaste archivos que también modificaron el remoto, entonces vas a tener un **merge conflict**</a><sup>[3](#ref3)</sup>.

```
$ git pull
remote: Counting objects: 126, done.
remote: Compressing objects: 100% (77/77), done.
remote: Total 126 (delta 56), reused 113 (delta 46), pack-reused 0
Receiving objects: 100% (126/126), 12.56 KiB | 321.00 KiB/s, done.
Resolving deltas: 100% (56/56), completed with 10 local objects.
From https://github.com/aleperaltabazas/un-repo-copado
 + 77c42e1...d0ca9b3 master     -> origin/master  (forced update)
Auto-merging launch
CONFLICT (content): Merge conflict in launch
```

Un merge conflict es una situación bastante... ¿interesante? La verdad que no hay forma de endulzarlo: es una situación horrible. Te escribe por todos lados cosas así

```
<<<<<<< HEAD
cd ~/CompReemp/
chmod u+x *.rmp
=======
cd ~/Prueba2/
chmod u+x *.reemp
>>>>>>> d0ca9b3e32f36ea9d70a02e1057c4a0663359422
```

No hay una forma linda de resolver un merge conflict; tampoco es algo tan difícil. Una opción es trabajar con una branch alterna. Hay otras formas, feas, poco profesionales que preferiría no revelar, pero consiste en, en pocas palabras, hacer un backup de los archivos locales y volver a clonar el repo.

# <a name="crear_repo"></a> Cómo crear un repo

Hasta acá estuvimos trabajando con un repo que alguien nos dio, un repo ya existente. Pero también podremos querer crear nuestros propios repos, para otros proyectos o lo que sea.  El punto es que queremos crear un repo. Bueno, es simple, vamos a https://github.com, si no tenemos la sesión iniciada lo hacemos, y hacemos click en "new repository". Nos va a pedir que le pongamos un nombre al repo - asegurate que sea un nombre copado, pero no muy largo! Después te va a dar paja escribir todo. Si querés le ponés descripción, si no, no. Luego, elegimos si queremos que el repo sea público o privado<sup>[4](#ref4)</sup>. Finalmente, hay una checkbox preguntando si queremos inicializar el repo con un README. Por ahora vamos a dejarla desmarcada, pero ya vamos a ver qué hace marcar esta caja.

![](https://i.imgur.com/EtGvnIy.png)

Ahora que ya hicimos todo esto nos va a llevar a nuestro repo, pero como no tiene _nada_, nos va a dar 4 opciones para empezar a cargar archivos. Queremos elegir la segunda.

![](https://i.imgur.com/Xv4JWSr.png)

Desde acá la cosa es bastante simple, es cuestión de copiar y pegar los comandos que dice, de forma secuencial, y listo, creamos un repo que tiene un solo archivo, el README. Ya podemos usar `git clone`, `git push`, etc.

Volviendo a la cajita del README. Si marcamos esta cajita, GitHub ya hace todo este proceso, pero de forma remota, así que en vez de tener que hacer estos pasos, simplemente clonamos el repo (que va a tener un solo archivo, el README). ¿Ventaja de esto? Ahorra 1 minuto de tiempo, ponele, en tipear todo. Además, si creamos un proyecto en esa carpeta, ya tengo un repo preparado para trackear los archivos del proyecto. ¿Desventajas? Si ya tengo un proyecto creado y quiero subirlo a Git, tendría que crear un proyecto nuevo en el repo clonado e importar el viejo (creo que copiar no sirve por unas cuestiones de metadata).

# Eso fue todo

Creo.

Git tiene muchos más comandos, pero esto es lo básico y más usado. Siempre son más que libres de seguir investigando sobre la magia en internet.

***

### <a name="referencias"></a> Referencias

<a name="ref1"></a> [1]: para mayor profundidad respecto a comandos Bash, pueden referirse a la [guía de Fede](https://github.com/fedescarpa/example/wiki/Bash-101 "Bash 101"), o simplemente buscar en google "how to do X from bash terminal".

<a name="ref2"></a> [2]: para mayor información sobre branches: https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is

<a name="ref3"></a> [3]: esto no es necesariamente cierto. El merge conflict en realidad se da cuando tanto el remoto como el local tocaron la _misma línea_ de un archivo. ¿Cómo sabe Git con que línea quedarse? La cosa es que si en el remoto y el local se tocó el mismo archivo, pero en líneas diferentes, **no** hay merge conflict, solo merge.

<a name="ref4"></a> [4]: GitHub tiene un pack estudiantil que pueden pedir [acá](https://education.github.com/pack) con el mail estudiantil, que les da acceso a repos privados gratis por dos años y no se que otra cosa. Pueden pedirlo ahora o cuando mejor les parezca.