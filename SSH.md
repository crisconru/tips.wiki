# SSH

## Instalación y configuración

### Instalar Servidor

```bash
sudo apt install openssh-server
```

### Instalar Cliente

```bash
sudo apt install openssh-client
```

### Configuración

El fichero de configuración se suele encontrar en `/etc/ssh/sshd_config`  

## Acceso con usuario-contraseña

Lo típico para iniciar sesión en SSH es usar las credenciales del usuario y contraseña

```bash
ssh <usuario>@<ip>
```

O también se puede usar  

```bash
ssh -l <usuarios> <ip>
```

Luego nos pedirá la contraseña, y la primera vez nos pedirá aceptar la conexión.

### Ejecutar comandos sin abrir una terminal remota

También se pueden ejecutar comandos o scripts sin abrir una consola remota

```bash
ssh <user>@<ip> <comando>
ssh <user>@<ip> '<script>'
```  

## Acceso con par clave público-privada sin passphrase

Lo lógico en SSH es usar el par claves público-privada para acceder por SSH

1. Crear par de clave privada-pública

    * Para crear el par de claves usamos el comando
  
      ```bash
      ssh-keygen -t <algoritmo>
      ```

      * `<algortimo>` -> `dsa` | `ed25519` | `rsa` | `rsa1`
    * Saldrá un diálogo y nos pedirá el nombre para el fichero.
    * También nos pedirá un `passphrase` (frase de paso), que es opcional, lo dejamos en blanco.
      * Esto lo vemos en la siguiente sección.
    * Esto generará dos ficheros, por ejemplo si usamos rsa y el nombre por defecto, tendremos:
      * En **~/.ssh/** los ficheros de claves.
      * **id_rsa** clave privada.
      * **id_rsa.pub** clave pública.

2. Copiar clave pública
  
    * Para poder acceder con este método, hay que "publicar" la clave pública en el equipo remoto.
    * Esto consiste en meter la clave pública en el fichero **~/.ssh/authorized_keys** del equipo remoto.
    * Hay varios métodos pero el más sencillo es con el comando
  
      ```bash
      ssh-copy-id -i <ruta al fichero de clave privada> <usuario>@<ip>
      ```

    * Por ejemplo, si queremos copiar nuestra rsa clave que está en **~/.ssh/** en el equipo con usuario **pepe** con la ip **192.168.1.13** haremos  

      ```bash
      ssh-copy-id -i ~/.ssh/id_rsa pepe@192.168.1.13
      ```

Ahora para acceder no nos pedirá contraseña.  
Las ventajas de esto es:

* Es más seguro
* Si se cambia el password del usuario, nosotros no necesitaremos saberlo.

## Acceso con par público-privada con passphrase

4. Acceder con PASSPHRASE
    * Si añadimos una passphrase a nuestro par de claves, al acceder por ssh nos la pedirá, en lugar del usuario y la contraseña.
    * Ventaja:
      * Si alguien nos roba la clave privada, no podrá usarla si no sabe la passphrase.
      * Aunque para nosotros a efectos prácticos es parecido a acceder con usuario y clave. Para que sea más cómodo esto, usamos el programa **ssh-agent**, y así solo tendremos que poner el passphrase la primera vez y ya está.
5. Usar el ssh-agent
    1. Comprobamos que esté ejecutando ssh-agent

        ```bash
        ps aux | grep ssh-agent
        ```

        * Si no se está ejecutando lo activamos con

        ```bash
        ssh-agent /bin/bash
        ```

    2. Una vez se está ejecutando, se añade la clave privada

        ```bash
        ssh-add <ruta fichero calve privada>
        ```

        * Por ejemplo

        ```bash
        ssh-add ~/.ssh/id_rsa
        ```

    3. Utilidades de **ssh-agent**:
          1. Ver las claves cargadas

              ```bash
              ssh-add -L
              ```

          2. Ver sus huellas

              ```bash
              ssh-add -l
              ```

          3. Para eliminar una clave

              ```bash
              ssh-add -d <fichero-clave-privada>
              ```

          4. Eliminar todas las claves

              ```bash
              ssh-add -D
              ```

6. Crear clave pública (si no existe) desde la clave privada

    * Supongamos que por lo que sea solo tenemos una clave privada y queremos generar la pública
  
        ```bash
        ssh-keygen -y -f <fichero clave privada> >> <fichero clave pública>
        ```

        * Por ejemplo

        ```bash
        ssh-keygen -y -f id_rsa >> id_rsa.pub
        ```

    * El proceso inverso, sacar la privada de la pública, no es posible.

## ACCESO A GITHUB CON PAR CLAVES PÚBLICO-PRIVADA

1. Generar par de claves con passphrase mediante

    ```bash
    ssh-keygen -t rsa -b 4096 -C "<github email>"
    ```

2. Añadir la clave al ssh-agent  

    ```bash
    ssh-add -K <ruta al fichero de clave privada>
    ```

3. Añadir la clave pública en Github
   1. Copiar la clave pública en el clipboard

       ```bash
       pbcopy < <ruta al fichero de clave pública>
       ```

   2. Pegar la clave pública en Github
      1. Ir a **Settings** -> **SSH and GPG Keys** -> **New SSH** or **Add SSH Key**
      2. Poner un título para que se entienda de que equipo es la clave y pegar la clave en el campo **Key**
      3. Por último, darle al botón **Add SSH key**, confirmar y listo.

## Túneles SSH