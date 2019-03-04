# SSH

## CONFIGURACIÓN

El fichero de configuración se suele encontrar en **/etc/ssh/sshd_config**  

## ACCESO CON USUARIO/CONTRASEÑA

Lo típico para iniciar sesión en SSH es usar las credenciales del usuario y contraseña   
`ssh <usuario>@<ip>`  
O también se puede usar  
`ssh -l <usuarios> <ip>`  
Luego nos pedirá la contraseña, y la primera vez nos pedirá aceptar la conexión.

### COMANDOS REMOTOS SIN CONECTAR

También se pueden ejecutar comandos o scripts sin "abrir" una sesión"  
`ssh <user>@<ip> <comando>`  
`ssh <user>@<ip> '<script>'`  

## ACCESO CON CLAVE PÚBLICO/PRIVADA

Lo lógico en SSH es usar el par claves público/privada para acceder por SSH

### 1) CREAR CLAVE PRIVADA

Para crear la clave privada usamos el comando  
`ssh-keygen -t <algoritmo>`  
siendo el algortimo dsa | ed25519 | rsa | rsa1. Saldrá un diálogo y nos pedirá el nombre para el fichero, así como un passphrase (frase de paso). Esto generará dos ficheros, por ejemplo si usamos rsa y el nombre por defecto, tendremos en **~/.ssh/** los ficheros **id_rsa** e **id_rsa.pub**, siendo cada uno los relativos a la clave privada y pública respectivamente.

### 2) COPIAR CLAVE PÚBLICA

Para poder acceder con este método, hay que "publicar" la clave pública en el equipo remoto. Esto consiste en meter la clave pública en el fichero **~/.ssh/authorized_keys** del equipo remoto. Hay varios métodos pero el más sencillo es con el comando  
`ssh-copy-id -i <ruta al fichero de clave privada> <usuario>@<ip>`  
Por ejemplo, si queremos copiar nuestra rsa clave que está en **~/.ssh/** en el equipo con usuario **pepe** con la ip **192.168.1.13** haremos  
`ssh-copy-id -i ~/.ssh/id_rsa pepe@192.168.1.13`  

### 3) ACCEDER SIN PASSPHRASE

Ahora para acceder no nos pedirá contraseña. La ventaja de esto es que, aparte de más seguro, si se cambia el password del usuario, nosotros no necesitaremos saberlo.

### 4) ACCEDER CON PASSPHRASE

Si añadimos una passphrase a nuestro par de claves, al acceder por ssh nos la pedirá. Las ventaja de esto es que si alguien nos roba la clave privada, no podrá usarla si no sabe la passphrase. Aunque para nosotros a efectos prácticos es parecido a acceder con usuario y clave. Para que sea más cómodo esto, usamos el programa **ssh-agent**, y así solo tendremos que poner el passphrase la primera vez y ya está.

1. Comprobamos que esté ejecutando ssh-agent con `ps aux | grep ssh-agent`
   * Si no se está ejecutando lo activamos con `ssh-agent /bin/bash`
2. Una vez se está ejecutando, para añadir la clave privada se hace `ssh-add <ruta fichero calve privada>`
   Por ejemplo `ssh-add ~/.ssh/id_rsa`
3. Utilidades de **ssh-agent**:
   1. Podemos ver las claves cargadas con `ssh-add -L`
   2. Podemos ver sus huellas con `ssh-add -l`  
   3. Para eliminar una clave se usa `ssh-add -d id_rsa`
   4. Para eliminar todas las claves `ssh-add -D`  

### NOTA: CREAR CLAVE PÚBLICA SI NO EXISTE

Supongamos que por lo que sea solo tenemos una clave privada y queremos generar la pública, haríamos  
`ssh-keygen -y -f <fichero clave privada> >> <fichero clave pública>`  
Por ejemplo  
`ssh-keygen -y -f id_rsa >> id_rsa.pub`  
El proceso inverso, sacar la privada de la pública, eso no es posible.

## ACCESO A GITHUB CON PAR CLAVES PÚBLICO/PRIVADA

1. Generar par de claves con passphrase mediante  
`ssh-keygen -t rsa -b 4096 -C "<github email>"`  
2. Añadir la clave al ssh-agent  
`ssh-add -K <ruta al fichero de clave privada>`  
3. Añadir la clave pública en Github
   1. Copiar la clave pública en el clipboard con  
   `pbcopy < <ruta al fichero de clave pública>`  
   2. Pegar la clave pública en Github
      1. Ir a **Settings** -> **SSH and GPG Keys** -> **New SSH** or **Add SSH Key**
      2. Poner un título para que se entienda de que equipo es la clave y pegar la clave en el campo **Key**
      3. Por último, darle al botón **Add SSH key**, confirmar y listo.