# Parts #
## Motors ##
2-3x [TowerPro MG996R Servomotor](https://www.didacticaselectronicas.com/index.php/elementos-electromecanicos/motores-y-solenoides-1/servomotores-1/servo-digital-de-alto-torque-tower-pro-55g-servomotor-engranajes-met%C3%A1licos-detail)

## Batteries ##
- 2x 2200mAh 3.7V 18650 batteries from Suconel.
- [18650 dual battery holder](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/portabaterias/base-para-bateria-2-portapilas-portabater%C3%ADas-holder-base-bater%C3%ADas-18650-serie-soporte-detail)
- 18650 charger. Combination of [battery holder](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/portabaterias/base-para-bateria-4-portapilas-portabaterias-holder-18650-bater%C3%ADas-soporte-detail) and FC-75 charging chip (available at DidactasElectronicas). Chargeable via microUSB.

### Charger Notes ###
- Will want to replace 18650 charger with one that can charge 2-4 batteries at once
- And one that has variable voltage output to limit battery degradation over time (this is something that @olivervogelreed has mentioned).

### Expected Battery Life ###
- Battery energy capacity: 2 * 2200 mAh * 3.7 V = 58 kJ
- Worst-case motor power usage: 3 * 6 V * 1.4 A (stall current, will be less than this) = 25.2 Watts
- ~40 minute peak power usage run time. Which means all 3 motors moving under full load.
- We want at >12 hours active under "normal usage conditions" (determine what these are exactly)
We want <8 hours charge time

This may be sufficient depending on expected usage by patient.
Ways to improve battery life would be:
- Using higher capacity 18650 batteries, such as [3000mAh](https://www.didacticaselectronicas.com/index.php/baterias-cargadores/recargables-1/tipo-lipo-1/3-7v/18650-bater%C3%ADa-pila-recargable-litio-pol%C3%ADmero-lipo-3-7v-1s-detail) and [4000mAh](https://suconel.com/nueva3/tienda/bateria-recargable-3-7v-4000mah-con-circuito-de-proteccion-de-descarga/) versions.
- Putting 4x 18650 batteries on arm instead of 2
- Giving patient 2 spare 18650s to carry around with them that they can replace when needed.

## Micro controller ##
- 1x Arduino Uno

### Notes ###
- To be replaced with PCB in future?

## Power conversion ##
- 1x [L7805](https://co.mouser.com/ProductDetail/STMicroelectronics/L7805CV?qs=9NrABl3fj%2FqplZAHiYUxWg%3D%3D) (5 V)
- 3x [L7806](https://co.mouser.com/ProductDetail/STMicroelectronics/L7806CV?qs=sGAEpiMZZMtUqDgmOWBjgFT73J8IMPhWn3oyaqsDhaY%3D) (6 V) voltage regulators, each one capable of handling 1.5 A.
- 4x 0.1 μF capacitors, 1 per voltage regulator.

### Notes ###

## Misc electronics ##
- Wire
- Solder
- Breadboard/stripboard