# Objetivo

Desarrollar una placa con temática navideña que contenga un mínimo de 10 componentes SMD, los cuales deben incorporarse en un esquemático, diseñarse en una placa, cortarse y, finalmente, soldarse para que funcionen en conjunto y enciendan LEDs en serie.

# Paso 1: Esquematico

![MunecoEsquematico](recursos/archivos/EsquematicoMuneco.png){ width="1000" style="display: block; margin: 0 auto;" }

En el esquemático, los materiales utilizados fueron:

- 10 diodos (o LED)

- 10 resistencias de 470 Ω

- 1 temporizador 555 (o circuito integrado 555)

- 1 resistencia de 1 kΩ

- 1 resistencia de 10 kΩ

- 1 capacitor de 22 µF

- 1 interruptor (switch)

- 1 portapilas para batería CR2025

La idea del proyecto es que los diodos estén conectados en serie con sus respectivas resistencias y acoplados al circuito 555 para parpadear en secuencia. Asimismo, las resistencias de 1 kΩ y 10 kΩ junto con el capacitor de 22 µF regulan el tiempo (los segundos) entre cada parpadeo.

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

<div style="display: flex; justify-content: center;">
  <iframe width="315" height="560"
    src="https://www.youtube.com/embed/RE54EbsZxCQ"
    title="Muneco 1"
    allowfullscreen></iframe>
</div>

<div style="display: flex; justify-content: center; flex-wrap: wrap; gap: 20px;">
  <iframe width="315" height="560"
    src="https://www.youtube.com/embed/Rd0mLE6-0-U"
    title="Muneco 2"
    allowfullscreen></iframe>
</div>
