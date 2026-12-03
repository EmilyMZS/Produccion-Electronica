# Objetivo

Desarrollar una placa estilo Game Boy con botones, pantalla y un microcontrolador XIAO que gestione la jugabilidad y la visualización en pantalla.

# Paso 1: Esquematico

![BOYEsquematico](recursos/archivos/EsquematicoBOY.png){ width="1000" style="display: block; margin: 0 auto;" }

En el esquemático, los materiales utilizados fueron:

- 6 botones 

- 1 pantalla LCD St7735 (Pin headers de 8 entradas)

- XIAO ESP32S3

El funcionamiento consiste en que, inicialmente, una batería energiza toda la placa, encendiendo así tanto el microcontrolador XIAO como la pantalla. Una vez encendidos, la XIAO ejecuta el código cargado y la pantalla muestra la interfaz; al mismo tiempo, los botones envian señales al microcontrolador para ejecutar los comandos programados.

# Paso 2: Editor de Placas

![MunecoPlaca](recursos/archivos/PlacaMuneco.png){ width="1000" style="display: block; margin: 0 auto;" }

Una vez hecho el esquemático, acomodamos todo para que quedara con el contorno temático de Navidad, asegurándonos de cumplir con todas las especificaciones y reglas establecidas para la categoría de KiCad.

# Paso 3: MonoFAB y Soldadura

![Muneco4](recursos/archivos/Muneco4.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![Muneco3](recursos/archivos/Muneco3.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![Muneco2](recursos/archivos/Muneco2.jpeg){ width="700" style="display: block; margin: 0 auto;" }

En el paso de la monoFab se siguió todo el procedimiento establecido para esa categoría y, para soldar, usamos encapsulado (tamaño) 1206 en todos los componentes.

Desafortunadamente, no pudimos conseguir el portapilas por su baja disponibilidad en tiendas, por lo que nos vimos obligados a soldar un conector para pila de 9 V y pegarlo en la parte trasera de la placa.

# Paso 4: Resultados Finales

![Muneco1](recursos/archivos/Muneco1.jpeg){ width="700" style="display: block; margin: 0 auto;" }
