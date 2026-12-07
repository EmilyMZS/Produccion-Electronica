# Objetivo

Desarrollar una placa estilo Game Boy con botones, pantalla y un microcontrolador XIAO que gestione la jugabilidad y la visualización en pantalla.

# Paso 1: Esquematico

![BOYEsquematico](recursos/archivos/EsquematicoBOY.jpeg){ width="1000" style="display: block; margin: 0 auto;" }

En el esquemático, los materiales utilizados fueron:

- 6 botones pulsador táctil 12 × 12 × 7.3 mm (4 pines) con capuchón redondo.

- 1 pantalla LCD St7735 (8 pines).

- XIAO ESP32S3

- 6 resistencias de 510 ohms

- 1 resistencia de 100 ohms

El funcionamiento consiste en que, inicialmente, una batería energiza toda la placa, encendiendo así tanto el microcontrolador XIAO como la pantalla. Una vez encendidos, la XIAO ejecuta el código cargado y la pantalla muestra la interfaz; al mismo tiempo, los botones envian señales al microcontrolador para ejecutar los comandos programados.

# Paso 2: Editor de Placas

![BOYPlacaArriba](recursos/archivos/PlacaBOYarriba.jpeg){ width="1000" style="display: block; margin: 0 auto;" }
![BOYPlacaAbajo](recursos/archivos/PlacaBOYabajo.jpeg){ width="1000" style="display: block; margin: 0 auto;" }

Este proyecto fue desarrollado en Altium, ya que utilizamos ambas caras de la placa, y se mandó a fabricar a JLCPCB.

# Paso 3: JLCPCB

![BOYJLC](recursos/archivos/BOYJLC.jpeg){ width="1000" style="display: block; margin: 0 auto;" }

Dentro de JLCPCB, mandamos la placa a fabricar junto con otros compañeros de nuestra clase, por lo que tardó aproximadamente 2 semanas en enviarse y se entregaron 5 placas.

# Paso 4: Soldadura

![BOY4](recursos/archivos/BOY4.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![BOY3](recursos/archivos/BOY3.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![BOY2](recursos/archivos/BOY2.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![BOY1](recursos/archivos/BOY1.png){ width="700" style="display: block; margin: 0 auto;" }

Desafortunadamente, no conseguimos baterías para la placa por cuestiones de tiempo y desarrollo del proyecto, por lo que al final se realizó un puente entre el pin ground (GND) de la pantalla y uno de los botones. De este modo, se cerró el circuito para que toda la placa funcione mientras el microcontrolador XIAO esté conectado a una computadora o a una power bank. Por esto mismo, no se utilizo al final el switch con el cual se iba a encender o apagar.

# Paso 5: Modelaje 3D

Una vez que todo estuvo soldado, se empezó a realizar el diseño 3D de la carcasa de la Game Boy, en la cual se tuvieron en cuenta la posición de los botones, la pantalla y la altura necesaria para que todos los componentes cupieran dentro, además de un orificio para el cable que va conectado al microcontrolador XIAO.

![CajaBOY1](recursos/archivos/CajaBOY1.png){ width="700" style="display: block; margin: 0 auto;" }
![CajaBOY2](recursos/archivos/CajaBOY2.png){ width="700" style="display: block; margin: 0 auto;" }
![CajaBOY3](recursos/archivos/CajaBOY3.png){ width="700" style="display: block; margin: 0 auto;" }

# Paso 6: Resultados Finales

![FInal1](recursos/archivos/FantasmaFinal1.jpeg){ width="700" style="display: block; margin: 0 auto;" }
![Final2](recursos/archivos/FantasmaFinal2.png){ width="700" style="display: block; margin: 0 auto;" }

<div style="display: flex; justify-content: center; flex-wrap: wrap; gap: 20px;">
  <iframe width="315" height="560"
    src="https://www.youtube.com/embed/k0vlfVr6Yx0"
    title="Placa 1"
    allowfullscreen></iframe>
  
  <iframe width="315" height="560"
    src="https://www.youtube.com/embed/UHAip0guSsw"
    title="Placa 2"
    allowfullscreen></iframe>

  <iframe width="315" height="560"
    src="https://www.youtube.com/embed/EP-W_OOtYQE"
    title="Placa 3"
    allowfullscreen></iframe>
</div>
