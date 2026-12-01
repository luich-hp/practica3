# Instituto Tecnológico Nacional de México Tecnológico de Milpa Alta II 
# Alderete Morales Luis Ángel 241190079 
# FUNDAMENTOS DE SOFTWARE
## Práctica 3: Conflictos de fusión, stash y colaboración
---

https://github.com/luich-hp/practica-git.git link del repositorio que se uso en la practica
#### Parte A. Guardar cambios a medias con stash
- Primero entramos a nuestra carpeta creada en la practica pasada y seleccionamos la rama de master, actualizamos nuestro repositorio y consultamos el status
![img1](image.png)

- ahora vamos a realizar unos cambios sin terminarlos, primero se agrego un nuevo mensaje y posterior vemos el status donde vemos que la carpeta sigue como modicicando, posteriror guardamos los datos con **git stash push** y volvemos a consultar el status donde veremos que no hay nada pendiente y por ultimo con *git stash list* nos mostrara las modificaciones que tenemos guardadas temporalmente
![img2](image-1.png)

- Como proximo paso lo que se hace es crear una nueva rama en la cual trabajaremos, primero le agregaremos un cambio a el readme, se le agrega un commit, nos regresamos ala rama de master y juntamos ambas ramas con *Merge*

![img3](image-2.png)

- Ahora vemos los cambios que se guardaron temporalmente con *git stash pop* y posterior vemos el status viendo los cambios y modificaciones que hay por hacer y vemos el archivo pendientes

![img4](image-3.png)

- Ahora lo que se hace es subir todo a el repositorio con *git add ., git commit y git push* 

![img5](image-4.png)

### Parte B. Provocar y resolver un conflicto de fusión

- Ahora en esta parte lo que se hace es vamos a crear una nueva rama y dentro de ella vamos a modificar el nombre del archivo, guardaoms temporalmente los cambios y le agregamos un commit

![img6](image-5.png)

- Como proximo paso lo que se hara es en la rama de master crear una nueva rama *version-b* y entramos en la misma, lo que se hara es cambiarle el nombre y subirla con su respectivo commit
![img8](image-7.png)

- ahora una ves dentro de la rama principla vamos a fuionar la version-a y asi mismo vamos a fucionar la version-b pero en este caso a el fucionarlos nos marcara error 
![img7](image-6.png)

- ahora a el ver el status y leer el archivo lp que veremos es que se agregaron algunos cambios donde HEAD sera <<<< mostrando el inicio de la version actual.
ahora el ====== sera el separador entre ambas versiones 
y >>>>> sera el fin de la version que se intentarion fucionar

![img9](image-8.png)

- Ahora lo que se hace es modificar el archivo con nano y ahi mismo borrar los >>>>,<<<<,====.
asi mismo subir temporalmente los archivos y agregarle un commit.
asi mismo con *git log --oneline --graph* veremos un grafico donde vemos que las ramas a y b se unen en un commit de fusion

![img10](image-9.png)

- Ahora se va a limpiar las versiones eliminando su contenido y subimos todo a el repositorio
![img11](image-10.png)

### Parte C. Simular colaboración: dos copias del mismo repositorio

- En esta parte lo que se hace es clonar el repositorio y guardarlo en *practica-git-compañera* y posterior entar ala carpeta.
La *compañera* entra y agrega un mensaje con echo el cual se guardara en pendientes.md y subiendolo a espera.
Posterior se le agrega un commit el cual agrega nombre a el cambio en github y con git push se sube a el repositorio
![img12](image-11.png)

- regresamos ala carpeta de git y vemos que el commit de la compañera aun no es visilbe y se ve cuales hay solo los tres primeras lineas, seguido con los comandos *git fetch* descarga la informacion pero no los modifica y *git log --oneline master..origin/master* podemos ver los cambios que traeremos
![img13](image-12.png)



- ahora podemos ver loc cambios ya realizados vemos el revisar documentacion en nuestro archivo
![img14](image-13.png)


- ahora se hace un push donde primero entramos ala practica de la compañera y se agrega un mensjae el cual se guarda en pendientes.md, posterior a eso se sube y se le agrega su commit para verlo en los cambios

![img15](image-14.png)


- ahora en nuestra practica y agregamos un mensaje y asi mismo su commit y se suben a el repositorio pero nos da error ya que git proteje de pisar el trabajo de otra persona
 ![img16](image-15.png)

 - ahora vemos el status de git para ver el error y solocionarlo como en la parte b primero abrimos el archivo y borramos las >,< y = para ello usamos nano para poder leer el archivo y editarlo y guardamos el archivoy posteiror a eso guardamos subimos ela archivo a el repositorio

![alt text](image-16.png)
![alt text](image-17.png)

### Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

- ahora en esta parte primero entramos a el enlace https://github.com/octocat/Spoon-Knife y ahi en ese mismo archivo crearemos una rama para contribuir a ese repositorio, cuando tengamos la rama podremos copiar la url para conectarla a gid y trabjar en ella y podremos ver la original y la rama nuestra
![alt text](image-18.png)

- Ahoraen esta parte ya teniendo nuestra url de nuestro repositorio https://github.com/luich-hp/Spoon-Knife_nuevo, vamos crear una rama y agregaremos un mensaje asi mismo lo guardaremos en el archivo salido
- posteiror lo subimos sin olvidar su commit y con esto subimos nuestro texto
![alt text](image-19.png)
![alt text](image-20.png)
- ahora creamos una pull request en el cual le agregaremos nomre y una descrpcion
![alt text](image-21.png)
- matenemos nuestro fork actualizado
![alt text](image-22.png)


### Parte E. Etiquetas (tags) para marcar versiones
- Las etiquetas señalan un commit importante

![alt text](image-23.png)

- aqui en la carpeta de practica-git vamos a colocar un tag el cual sera el de la version

#### Practica final
![alt text](image-24.png)
![alt text](image-25.png)
se uso git stash para gaurdar temporalmete iun cambio que un no se habia concluido y despues se cambip ala rama de master para hacer una correccion y posteriror regrese ala rama de fin y recupere los cambios con git stash pop y al final comprobre que git stash estara vacio

## conclusion

git es un buen lugar para guardar, compartir imofrmacion de trabajos o algun dato.
es algo compejo por el echo de los ocmandos que tienen que ser los correctos ya que por faltas de ortigrafia te puede marcar error asi mismo el echo d poder mostar e codigo o miles de forms para compartir nuestro trabajo es muy versatil para ello
el echo de guaradar la imformacin es muy buena asi mismo para guardar como "copias de seguridad" de tus archivos en git es muy buena
