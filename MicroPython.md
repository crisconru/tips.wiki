# Micropython

La información oficial de Micropython está en su web -> [Documentación Oficial](http://docs.micropython.org/en/latest/index.html)  

## ESP8266

### Instalación

Enlaces de ayuda:

* El tutorial oficial (en inglés) está -> [aquí](http://docs.micropython.org/en/latest/esp8266/tutorial/intro.html).
* Se recomienda el tutorial en español de Python Canarias -> [aquí](https://github.com/pythoncanarias/upython#pasos-previos).

Para instalar micropython en nuestra placa hay que seguir los siguientes pasos:

1. Hay que instalar `esptool` en Python (se recomienda usar un virtualenv).

   ```bash
   pip install esptool
   ```

   Con el comando `esptool.py --help` podemos ver todas las opciones.

2. Descargar el firmware (se recomienda el último estable) -> [aquí](http://micropython.org/download#esp8266).
3. Conectar la placa por el USB y descubrir en que puerto está conectada.
4. 

## ESP32

Enlaces de ayuda:

* El tutorial oficial (en inglés) -> [aquí](http://docs.micropython.org/en/latest/esp32/tutorial/intro.html).
* Tutorial español de [Zerasul](https://github.com/zerasul) -> [aquí](https://github.com/zerasul/upython-book/blob/master/instalacion.md).

Para instalar micropython en nuestra placa hay que seguir los siguientes pasos:

1. Hay que instalar `esptool` en Python (se recomienda usar un virtualenv).

   ```bash
   pip install esptool
   ```

   Con el comando `esptool.py --help` podemos ver todas las opciones.

2. Descargar el firmware (se recomienda el último estable) -> [aquí](http://micropython.org/download#esp32).
3. Pene