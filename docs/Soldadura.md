# Introducción a Soldadura

## Herramientas a utilizar
Una vez desarrollada y cortada la placa, se necesitarán los siguientes materiales antes de comenzar a soldar:

1. Cautín con base o soporte para evitar quemaduras (30 a 60 W)
![Cautin](recursos/archivos/CautinBase.jpg){ width="300" style="display: block; margin: 0 auto;" }

2. Estaño
![estano](recursos/archivos/Estano.jpg){ width="300" style="display: block; margin: 0 auto;" }

3. Pasta o grasa para soldar (flux)
![grasa](recursos/archivos/Pasta.jpg){ width="300" style="display: block; margin: 0 auto;" }

4. Esponja húmeda / Lana metálica
![esponja](recursos/archivos/EsponjaSoldar.jpg){ width="300" style="display: block; margin: 0 auto;" } ![lana](recursos/archivos/MallaMetalica.jpg){ width="300" style="display: block; margin: 0 auto;" }

6. Pinzas
![pinzas](recursos/archivos/PinzasSMD.jpg){ width="300" style="display: block; margin: 0 auto;" }

7. Multímetro, para verificar continuidad
![multimetro](recursos/archivos/Multimetro.jpg){ width="300" style="display: block; margin: 0 auto;" }

8. Malla de cobre para desoldar / Succión de estaño
![malla](recursos/archivos/MallaCobreDesoldar.jpg){ width="300" style="display: block; margin: 0 auto;" }
![succion](recursos/archivos/SuccionEstano.jpg){ width="300" style="display: block; margin: 0 auto;" }


## Técnicas de soldadura

### Soldadura con Cautín: Componentes Through-Hole (THT)
Es la técnica estándar para componentes con pines pasantes (resistencias axiales, headers, capacitores electrolíticos).

Procedimiento paso a paso:

- Inserción: Coloca el componente en la PCB y dobla ligeramente sus pines por la cara inferior para evitar que se caiga.
![ThroughHole](recursos/archivos/ThroughHole.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Calentamiento simultáneo: Apoya la punta del cautín (preferiblemente tipo cincel) de manera que toque al mismo tiempo el pad de cobre y el pin del componente durante 1 a 2 segundos.

- Aporte de estaño: Acerca el hilo de soldadura al lado opuesto de donde está el cautín (sobre la unión caliente, nunca directamente sobre la punta del cautín).
![soldering1](recursos/archivos/SolderingProcess.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Retirada: Cuando el estaño fluya y rodee todo el pin formando un menisco cóncavo (forma de pequeño volcán), retira primero el estaño y medio segundo después el cautín.

- Corte: Corta el exceso de terminal con pinzas de corte al ras, sin dañar la unión.
  
- Criterio de calidad: Una buena unión debe verse brillante, lisa y con forma cóncava. Si parece una bola opaca o grumosa, es una soldadura fría.
![aftersolding](recursos/archivos/AfterSoldering.jpg){ width="500" style="display: block; margin: 0 auto;" }

  
### Soldadura SMD con Cautín (Montaje Superficial)

![ComponentesSMD](recursos/archivos/ComponentesSMD.jpg){ width="500" style="display: block; margin: 0 auto;" }

Para componentes sin pines pasantes (encapsulados 1206, 0805, 0603, SOIC, QFP). Técnica de "Fijación por un Pad" (Componentes de 2 terminales)
  
- Pre-estañado: Aplica una pequeña cantidad de flux y estaño en uno solo de los pads de la PCB.
![PreSMD](recursos/archivos/StepSolderingSMD.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Posicionamiento: Con unas pinzas antiestáticas (tweezers), sujeta el componente y acércalo al pad estañado.
![PinzasSMD](recursos/archivos/HoldingPinzasSMD.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Fijación: Funde el estaño del pad con el cautín mientras deslizas el componente a su posición exacta. Retira el cautín y mantén firme el componente 1 segundo hasta que solidifique.
  
- Soldadura del segundo extremo: Suelda el pad opuesto aplicando calor y estaño normalmente.
  
- Repaso: Opcionalmente, vuelve al primer pad con un poco de flux para asegurar un acabado uniforme.
![aftersoldingSMD](recursos/archivos/SMDsoldering.jpg){ width="500" style="display: block; margin: 0 auto;" }
  

### Técnica de Arrastre (Drag Soldering) (Circuitos integrados SOIC / QFP)

Ideal para microcontroladores o chips con múltiples pines muy juntos.

- Alineación y fijación: Alinea todos los pines sobre sus respectivos pads y suelda únicamente dos pines en esquinas opuestas para fijar el chip.
  
- Aplicación generosa de flux: Cubre toda la fila de pines con flux líquido o en gel (esto evita puentes de estaño).
  
- Arrastre: Usando una punta tipo pezuña (hoof/bevel) o cuchilla (knife) con una pequeña gota de estaño cargada, desliza la punta suavemente a lo largo de toda la fila de pines. La tensión superficial distribuirá el estaño en cada pad sin unirlos.

Video en Internet de Demostración: https://www.youtube.com/watch?v=wUyetZ5RtPs


### Soldadura con Pistola de Aire Caliente (Reflow / Hot Air)

Indispensable para componentes con pads ocultos (QFN, BGA), conectores plásticos delicados o para soldar múltiples componentes SMD simultáneamente.

![PIstola](recursos/archivos/SoldaduraPIstola.jpg){ width="500" style="display: block; margin: 0 auto;" }

Parámetros recomendados:
- Temperatura: 320 °C – 360 °C (ajustar según el tamaño del plano de tierra de la PCB).
  
- Flujo de aire: Bajo a medio (20 % – 40 %) para evitar que la presión del aire desplace los componentes pequeños.
  

Procedimiento:

- Aplicación de soldadura en pasta: Deposita pequeñas cantidades de pasta de soldar (solder paste) sobre cada pad usando una jeringa dispensadora o un esténcil metálico.
  
- Colocación: Ubica los componentes sobre la pasta con pinzas de precisión. No es necesario que queden perfectos al micrómetro, ya que la tensión superficial los autoalineará al fundirse.
  
- Precalentamiento: Mueve la boquilla en círculos a unos 3–5 cm de altura alrededor de la zona durante 15–20 segundos para templar la placa.
  
- Refusión (Reflow): Acerca la boquilla a 1.5–2 cm manteniendo movimientos circulares suaves hasta observar que la pasta gris opaca se transforma en metal líquido brillante y los componentes se asientan solos en su lugar.

![PIstola](recursos/archivos/SoldaduraPIstola1.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Enfriamiento: Retira la pistola verticalmente y deja enfriar la placa sin moverla.

### Técnicas de Desoldadura y Retrabajo (Rework)
Para corregir errores, retirar componentes dañados o limpiar exceso de estaño:

- Malla desoldadora (Solder Wick): Se coloca la trenza de cobre impregnada en flux sobre el exceso de estaño y se presiona con el cautín. Por capilaridad, el estaño líquido sube hacia la malla.

![Malla](recursos/archivos/MallaDesoldarProceso.jpg){ width="500" style="display: block; margin: 0 auto;" }

- Succión de estaño: Se calienta la unión con el cautín hasta fundir el estaño y se aspira con el desoldador para liberar el componente sin dañar la placa. Permite corregir errores y reutilizar piezas.

![Succionador](recursos/archivos/SuccionadorDesoldarProceso.jpg){ width="500" style="display: block; margin: 0 auto;" }
  
- Aleación de bajo punto de fusión (ej. ChipQuik): Se mezcla con la soldadura original de un integrado SMD; reduce la temperatura de fusión por debajo de los 100 °C y mantiene el metal líquido por varios segundos, permitiendo retirar chips complejos sin levantar pistas de cobre.
