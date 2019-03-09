# Micropython

La información oficial de Micropython está en su web -> [Documentación Oficial](http://docs.micropython.org/en/latest/index.html)  

## ESP8266

### Preparar placa ESP8266 con Micropython

Enlaces de ayuda:

* El tutorial oficial (en inglés) está -> [aquí](http://docs.micropython.org/en/latest/esp8266/tutorial/intro.html).
* Se recomienda el tutorial en español de Python Canarias -> [aquí](https://github.com/pythoncanarias/upython#pasos-previos).

Para instalar micropython en nuestra placa hay que seguir los siguientes pasos:

1. Hay que **instalar** `esptool` en Python (se recomienda usar un virtualenv).

   ```bash
   pip install esptool
   ```

   Con el comando `esptool.py --help` podemos ver todas las opciones.

2. **Descargar** el **firmware** (se recomienda el último estable) -> [aquí](http://micropython.org/download#esp8266).
3. **Conectar** la **placa** por el **USB** y **descubrir** en que **puerto** está conectada.
4. **Borrar** la **flash** de la placa con el comando

   ```bash
   esptool.py --port <puerto> erase_flash
   ```

   Por ejemplo  

   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   ```

5. **Flashear** la **placa** con el **firmware**

   ```bash
   esptool.py --port <port> --baud <baudios> write_flash --flash_size=detect 0 <fichero-de-firmware>
   ```

   Por ejemplo  

   ```bash
   esptool.py --port /dev/ttyUSB0 --baud 115200 write_flash --flash_size=detect 0 esp8266-20190125-v1.10.bin
   ```

   En algunas placas es probable que dé error y haya que añadir la opción `-fm dio`, ejemplo  

   ```bash
   esptool.py --port /dev/ttyUSB0 --baud 115200 write_flash --flash_size=detect -fm dio 0 esp8266-20190125-v1.10.bin
   ```

## ESP32

### Preparar placa ESP32 con Micropython

Enlaces de ayuda:

* El tutorial oficial (en inglés) -> [aquí](http://docs.micropython.org/en/latest/esp32/tutorial/intro.html).
* Tutorial español de [Zerasul](https://github.com/zerasul) -> [aquí](https://github.com/zerasul/upython-book/blob/master/instalacion.md).

Para instalar micropython en nuestra placa hay que seguir los siguientes pasos:

1. Hay que instalar `esptool` en Python (se recomienda usar un virtualenv).

   ```bash
   pip install esptool
   ```

   Con el comando `esptool.py --help` podemos ver todas las opciones.

2. **Descargar** el **firmware** (se recomienda el último estable) -> [aquí](http://micropython.org/download#esp32).
3. **Conectar** la **placa** por el **USB** y descubrir en que **puerto** está conectada.
4. **Borrar** la **flash** de la placa con el comando

   ```bash
   esptool.py --port <puerto> erase_flash
   ```

   Por ejemplo

   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   ```

5. **Flashear** la **placa** con el **firmware**

   ```bash
   esptool.py --chip esp32 --port <port> --baud <baudios> write_flash -z 0x1000 <fichero-de-firmware>
   ```

   Por ejemplo

   ```bash
   esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 115200 write_flash -z 0x1000 esp32-20190125-v1.10.bin
   ```

   En algunas placas es probable que dé error y haya que añadir la opción `-fm dio`, ejemplo

   ```bash
   esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash --baud 115200 -z 0x1000 -fm dio esp32-20190125-v1.10.bin
   ```
