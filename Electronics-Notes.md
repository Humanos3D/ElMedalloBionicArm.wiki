# Budget #
$300 USD cap on components (~ 900.000 COP)
* Not including fixed costs like rent, utilities etc.
* Also not including 3D printing costs
* But including mechanical components such as screws, cord, glue etc. as well

# Parts #
## Motors ##
- 2-3x TowerPro MG996R Servomotor. Source: [1+D](https://www.didacticaselectronicas.com/index.php/elementos-electromecanicos/motores-y-solenoides-1/servomotores-1/servo-digital-de-alto-torque-tower-pro-55g-servomotor-engranajes-met%C3%A1licos-detail), or [Bigtronica](https://www.bigtronica.com/centro/motores/servomotor/193-servomotor-estandar-de-alto-torque-mg996r-5053212001933.html?search_query=servo&results=19) = 48.000-72.000 COP total

## Batteries ##
- 2x 3.7V 18650 Li-ion batteries batteries in series. Currently using 2200mAh capacity (14 mil each from Suconel). Also available in [3000mAh](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/recargables-1/tipo-lipo-1/3-7v/18650-bater%C3%ADa-pila-recargable-litio-pol%C3%ADmero-lipo-3-7v-1s-detail), [4000mAh](https://suconel.com/nueva3/tienda/bateria-recargable-3-7v-4000mah-con-circuito-de-proteccion-de-descarga/), [4800mAh](https://www.bigtronica.com/centro/baterias-pilas-cargadores/baterias-li-ion/1850-bateria-litio-ion-18650-4800mah-5053212018504.html?search_query=18650&results=24) or [9800mAh](https://www.bigtronica.com/centro/baterias-pilas-cargadores/baterias-li-ion/277-bateria-litio-ion-18650-9800mah-5053212002770.html?search_query=18650&results=24) (unsure of battery qualities and if they have surge protection etc. at this price, may need to test) = ~20.000-36.000 COP total
- [18650 dual battery holder](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/portabaterias/base-para-bateria-2-portapilas-portabater%C3%ADas-holder-base-bater%C3%ADas-18650-serie-soporte-detail) = 2.800 COP
- 18650 charger: Currently using combination of [battery holder](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/portabaterias/base-para-bateria-4-portapilas-portabaterias-holder-18650-bater%C3%ADas-soporte-detail) and FC-75 charging chip (available at DidactasElectronicas). Chargeable via microUSB.
  - More permanent options. High quality options: [Double - 1+D](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/cargadores-1/cargador-balanceado-para-baterias-de-litio-18650-1-cargador-de-baterias-lipo-litio-pol%C3%ADmero-detail), or cheaper options: [Double - Bigtronica](https://www.bigtronica.com/centro/baterias-pilas-cargadores/baterias-li-ion/532-cargador-a-110vac-para-2-pilas-18650-5053212005320.html?search_query=18650+cargador&results=15), [Double - 1+D](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/cargadores-1/cargador-inteligente-para-baterias-de-litio-18650-de-36-37v-cargador-de-baterias-lipo-pol%C3%ADmero-3-7-detail), [Single - Suconel](https://suconel.com/nueva3/tienda/cargador-de-bateria-universal-li-ion-3-7v-dc-500ma/). = 7.000-28.000 COP
- 2x spare 18650s. To carry around with them and replace on arm as needed OR leave charging at home while they are out for the day. = Another 20.000-32.000 COP

### Charger Notes ###
- Will want to replace 18650 charger with one that can charge 2-4 batteries at once
- And one that has variable voltage output to limit battery degradation over time (this is something that @olivervogelreed has mentioned).

### Expected Battery Life ###
- Battery energy capacity: 2 * 2200-4000 mAh * 3.7 V = 58-106 kJ
- Worst-case motor power usage: 3 * 6 V * 1.4 A (stall current, will be less than this) = 25.2 Watts
- Voltage regulator efficiency = 60-70% for L7805, L7806 or LM323. But potentially up to 90% for some of the alternative suggestions by Julian.
- 25-60 minute estimated run time (2200-4000 mAh battery and 60-90% efficient voltage regulator) under peak power usage (all 3 motors moving constantly under full load).
- We want  >12 hours active under "normal usage conditions" (determine what these are exactly) and <8 hours charge time

### Safety Notes ###
The 18650 batteries can be quite dangerous and there is a high risk of fire of excessive heating in the event of a short circuit. Good 18650's will come with internal fuses but cheap ones may not (even if they claim otherwise!)

There needs to be careful considerations with exposed wires in the PCB design and making sure they never come into contact with the battery housing. I would suggest integrating the following:

* A fuse integrated within the battery compartment
* Have the on/off switch isolate both the positive and negative terminals coming from the battery holder.

## Micro controller ##
- 1x Arduino Uno such as [this](https://www.bigtronica.com/centro/sistemas-arduino/tarjetas-arduino/3-arduino-uno-smd-5053212000035.html?search_query=arduino&results=165) = 23.000 COP

### Notes ###
- To be replaced with smaller Arduino/PCB in future?

## Power conversion ##
- 2-3x [L7805](https://co.mouser.com/ProductDetail/STMicroelectronics/L7805CV?qs=9NrABl3fj%2FqplZAHiYUxWg%3D%3D) (5 V, 1.5 A) OR 1-2x [LM323](https://www.didacticaselectronicas.com/index.php/semiconductores/reguladores/reguladores-5v/regulador-de-voltaje-5v3a-encapsulado-to-220-detail) (5 V, 3 A) voltage regulators = 4.200-8.400 COP
- 4x 0.1 μF capacitors, 1 per voltage regulator. = ~1.000 COP

### Notes ###
- [L7806](https://co.mouser.com/ProductDetail/STMicroelectronics/L7806CV?qs=sGAEpiMZZMtUqDgmOWBjgFT73J8IMPhWn3oyaqsDhaY%3D) regulator not feasible with only 2x 18650 batteries as would require input of  > 8.5 V to actually provide 6 V power output.
- L7805 regulators only about 60-70% efficient in power conversion due to requiring 7.5 V input and only providing 5 V output.

#### Current Ideas for Alternatives: ####
1. Use 1x L7805 for Arduino and 2-3x L7806's (1 per motor) - Suggested by Jorge Protesis Avanzadas
  a. Issues: Input voltage from 18650s not high enough for L7806 to be useful, and 30-40% power loss.
2. Change voltage regulator to [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail) as recommended by @jprpower104.
More efficient because power regulation is based in PWM modulation, different to linear regulator based in power disipation. This improve life of battery and extend the time of charge.
However, can only handle 3 A. May need to find an alternative that can handle up to 4.5 A (or use two of them) if we are going to use 3 motors?
3. Use 1-2 of the regulators at [Didacticas Electronicas](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-fijas/5v) suggested by Jorge Protesis Avanzadas
4. [3.5 A option](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/reductor-step-down-salida-0-8v-24v-5a-lm2596-v-5a-fuente-voltaje-variable-alimentaci%C3%B3n-poder-detail) (can go up to 5 A with radiator) suggested by @jprpower104 as well. Claims 90% efficiency.

## Misc electronics ##
- Wire = ~2.000 COP?
- Solder = ~1.000 COP?
- Breadboard/stripboard = ~5.000 COP?