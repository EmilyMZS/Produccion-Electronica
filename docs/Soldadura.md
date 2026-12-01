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


## Pasos para soldar:
Una vez que tengamos listos los materiales, encenderemos el cautín (debe estar en su base) y esperaremos unos minutos a que alcance la temperatura adecuada (300 °C – 350 °C). Limpia los componentes que vas a soldar (por ejemplo, las patas de un resistor o el cable de cobre) y aplica una pequeña cantidad de flux o grasa para soldar en las uniones, ya que esto mejora la adherencia del estaño. Toca con la punta del cautín la superficie metálica o el cable durante 1 o 2 segundos, aplica un poco de estaño hasta cubrirlo con una fina capa brillante, retira el cautín y deja enfriar.

Después, sujeta los componentes en su posición (por ejemplo, el cable sobre la terminal). Si te ayuda, puedes fijar la placa para manipular mejor los componentes. Calienta la unión con el cautín durante 1 o 2 segundos, sin aplicar estaño todavía, y luego aplica el estaño en la zona calentada (no directamente sobre la punta del cautín). Deja que el estaño se funda y cubra completamente la unión. Retira el cautín y deja enfriar sin mover las piezas durante unos segundos. Si la unión queda opaca o con burbujas, puede haber una "soldadura fría", que no conduce bien.

Una vez terminada la soldadura, limpia bien la punta del cautín con la esponja húmedao lana metálica para retirar residuos y evitar dañarlo. Ahora ya puedes cortar los sobrantes de alambre con pinzas de corte. Asegúrate de que no haya demasiado flux y, en caso de que sí, límpialo con alcohol isopropílico y un cepillo.

Por último, verifica que la soldadura sea uniforme y sin grietas. Si es un circuito, utiliza un multímetro para comprobar la continuidad eléctrica. Si hay falsos contactos o uniones débiles, repite el proceso calentando y aplicando un poco más de estaño. Si no queda bien, puedes desoldar la parte defectuosa con ayuda de la malla de cobre o succión de estaño.

## Técnicas de soldadura

### Soldadura con Cautín: Componentes Through-Hole (THT)
Es la técnica estándar para componentes con pines pasantes (resistencias axiales, headers, capacitores electrolíticos).

Procedimiento paso a paso:

- Inserción: Coloca el componente en la PCB y dobla ligeramente sus pines por la cara inferior para evitar que se caiga.
  
- Calentamiento simultáneo: Apoya la punta del cautín (preferiblemente tipo cincel) de manera que toque al mismo tiempo el pad de cobre y el pin del componente durante 1 a 2 segundos.

- Aporte de estaño: Acerca el hilo de soldadura al lado opuesto de donde está el cautín (sobre la unión caliente, nunca directamente sobre la punta del cautín).
  
- Retirada: Cuando el estaño fluya y rodee todo el pin formando un menisco cóncavo (forma de pequeño volcán), retira primero el estaño y medio segundo después el cautín.

- Corte: Corta el exceso de terminal con pinzas de corte al ras, sin dañar la unión.
  
- Criterio de calidad: Una buena unión debe verse brillante, lisa y con forma cóncava. Si parece una bola opaca o grumosa, es una soldadura fría.

  
### Soldadura SMD con Cautín (Montaje Superficial)

Para componentes sin pines pasantes (encapsulados 1206, 0805, 0603, SOIC, QFP).

- Técnica de "Fijación por un Pad" (Componentes de 2 terminales)
  
- Pre-estañado: Aplica una pequeña cantidad de flux y estaño en uno solo de los pads de la PCB.
  
- Posicionamiento: Con unas pinzas antiestáticas (tweezers), sujeta el componente y acércalo al pad estañado.
  
- Fijación: Funde el estaño del pad con el cautín mientras deslizas el componente a su posición exacta. Retira el cautín y mantén firme el componente 1 segundo hasta que solidifique.
  
- Soldadura del segundo extremo: Suelda el pad opuesto aplicando calor y estaño normalmente.
  
- Repaso: Opcionalmente, vuelve al primer pad con un poco de flux para asegurar un acabado uniforme.
  

### Técnica de Arrastre (Drag Soldering) (Circuitos integrados SOIC / QFP)

Ideal para microcontroladores o chips con múltiples pines muy juntos.

- Alineación y fijación: Alinea todos los pines sobre sus respectivos pads y suelda únicamente dos pines en esquinas opuestas para fijar el chip.
  
- Aplicación generosa de flux: Cubre toda la fila de pines con flux líquido o en gel (esto evita puentes de estaño).
  
- Arrastre: Usando una punta tipo pezuña (hoof/bevel) o cuchilla (knife) con una pequeña gota de estaño cargada, desliza la punta suavemente a lo largo de toda la fila de pines. La tensión superficial distribuirá el estaño en cada pad sin unirlos.


### Soldadura con Pistola de Aire Caliente (Reflow / Hot Air)

Indispensable para componentes con pads ocultos (QFN, BGA), conectores plásticos delicados o para soldar múltiples componentes SMD simultáneamente.

Parámetros recomendados:
- Temperatura: 320 °C – 360 °C (ajustar según el tamaño del plano de tierra de la PCB).
  
- Flujo de aire: Bajo a medio (20 % – 40 %) para evitar que la presión del aire desplace los componentes pequeños.
  

Procedimiento:

- Aplicación de soldadura en pasta: Deposita pequeñas cantidades de pasta de soldar (solder paste) sobre cada pad usando una jeringa dispensadora o un esténcil metálico.
  
- Colocación: Ubica los componentes sobre la pasta con pinzas de precisión. No es necesario que queden perfectos al micrómetro, ya que la tensión superficial los autoalineará al fundirse.
  
- Precalentamiento: Mueve la boquilla en círculos a unos 3–5 cm de altura alrededor de la zona durante 15–20 segundos para templar la placa.
  
- Refusión (Reflow): Acerca la boquilla a 1.5–2 cm manteniendo movimientos circulares suaves hasta observar que la pasta gris opaca se transforma en metal líquido brillante y los componentes se asientan solos en su lugar.
  
- Enfriamiento: Retira la pistola verticalmente y deja enfriar la placa sin moverla.

### Técnicas de Desoldadura y Retrabajo (Rework)
Para corregir errores, retirar componentes dañados o limpiar exceso de estaño:

- Malla desoldadora (Solder Wick): Se coloca la trenza de cobre impregnada en flux sobre el exceso de estaño y se presiona con el cautín. Por capilaridad, el estaño líquido sube hacia la malla.

- Succión de estaño: Se calienta la unión con el cautín hasta fundir el estaño y se aspira con el desoldador para liberar el componente sin dañar la placa. Permite corregir errores y reutilizar piezas.
  
- Extractor por vacío (Solder Sucker): Se funde la unión THT con el cautín y se acciona el émbolo de succión inmediatamente para limpiar el orificio pasante.
  
- Aleación de bajo punto de fusión (ej. ChipQuik): Se mezcla con la soldadura original de un integrado SMD; reduce la temperatura de fusión por debajo de los 100 °C y mantiene el metal líquido por varios segundos, permitiendo retirar chips complejos sin levantar pistas de cobre.
