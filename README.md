# Proyecto Git Repositorio de práctica para aprender Git y GitHub. 
# On branch master

<!-- No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        notas.txt

nothing added to commit but untracked files present (use "git add" to track) -->


Datos del creador:
Nombre: Arthur
Fecha: 14/12/26
Descripcion: Este es el proyecto de evaluacion donde practicaremos git y probablemente algunas cosas mas

# 3.1 Cuestionario teórico

*¿Qué problema resuelve un sistema de control de versiones?*
Guardar el historial de cambios de un proyecto para poder volver a versiones anteriores, ver qué cambió y quién, y no perder trabajo.

*Diferencia entre local, centralizado y distribuido:* 
El local guarda el historial solo en tu máquina. El centralizado lo guarda en un servidor del que todos descargan y al que suben. El distribuido copia el repositorio completo (con todo el historial) en cada equipo, así que puedes trabajar sin conexión y no hay un único punto de fallo.

*¿Por qué Git es considerado un sistema distribuido?* 
Porque cada clone contiene el repositorio entero con todo el historial; no necesitas un servidor central para trabajar ni para consultar versiones antiguas.

*¿Qué significa que Git trabaja con instantáneas y no con diferencias?*
 Que en cada commit Git guarda una foto del estado de todos los archivos en ese momento, no las líneas modificadas respecto a la versión anterior. Si un archivo no cambió, solo se enlaza al ya guardado.

*Ventajas principales de Git:* 
Es rápido, funciona sin conexión, crear y fusionar ramas es muy fácil, todo se comprueba con checksums (no se puede corromper sin avisar) y cada copia es un repositorio completo.
# 4.1 ¿Qué carpeta oculta aparece y para qué sirve?

Aparece .git, que es donde Git guarda todo: el historial, la configuración del repositorio y las ramas. Si se borra, se pierde el repositorio.
# 4.3 Estados de los archivos

Al hacer git status por primera vez, README.md y notas.txt salían como untracked (no rastreado): Git no les presta atención todavía. Después de git add pasan a staged (preparado) y tras el commit quedan committed (confirmado).
4.4 Staging area

Tras git add README.md: en staging está solo README.md. notas.txt no, sigue como untracked.
# 4.5 Sobre el primer commit

*¿Qué guarda Git en un commit?* 
Una instantánea del proyecto (qué archivos hay y su contenido en ese momento) más metadatos: autor, fecha, mensaje y el hash del commit padre. Los archivos que no han cambiado no se guardan otra vez, solo se enlazan.

*¿Por qué es importante el mensaje del commit?* 
Porque explica qué introduce ese cambio y por qué. Un buen mensaje permite entender el historial sin leer el código; mensajes tipo "cambios" no sirven de nada.
# 4.7 Historial

*¿Qué información muestra cada commit?* 
Con git log: hash completo, autor, correo, fecha y mensaje. Con git log --oneline: hash abreviado y mensaje en una línea.

*¿Qué es el hash?* Un identificador único de 40 caracteres hexadecimales (SHA-1) que Git calcula a partir del contenido del commit.

*¿Por qué el historial es inmutable?* 
Porque cada commit contiene el hash de su padre: si modificas un commit antiguo cambia su hash y se rompe la cadena de todos los posteriores.
5.2 Conexión local–remoto

*¿Qué es origin?* 
El alias por defecto que Git asigna al repositorio remoto cuando lo añades con git remote add origin URL. Es solo un nombre cómodo para no escribir la URL en cada comando.

*¿Qué significa -u?* 
Es --set-upstream: además de subir los cambios, vincula la rama local main con origin/main, para que después baste con git push y git pull.
6.1 Ramas

*¿Qué representa una rama en Git?* 
Un puntero a un commit concreto, no una copia de archivos.

*¿Por qué Git las crea tan rápido?* 
Porque crear una rama solo consiste en escribir un pequeño archivo (nombre + hash del commit); no duplica nada.
6.3 Fusión

*¿Qué tipo de merge se produjo?* 
Fast-forward: como main no recibió commits mientras trabajaba en desarrollo, Git solo movió el puntero de main hacia adelante.

*¿Por qué no hubo conflictos?* 
Porque los archivos se modificaron solo en una rama y no había cambios incompatibles sobre las mismas líneas.