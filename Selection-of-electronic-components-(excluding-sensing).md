## Current Solution

Current using 2x [18650 batteries](https://suconel.com/nueva3/tienda/bateria-recargable-3-7v-4000mah-con-circuito-de-proteccion-de-descarga/) in series along with a [L7805](https://co.mouser.com/ProductDetail/STMicroelectronics/L7805CV?qs=9NrABl3fj%2FqplZAHiYUxWg%3D%3D) chip for voltage drop.

These are currently being used to power an Arduino Uno, and 3x [TowerPro MG996R servomotors](http://www.towerpro.com.tw/product/mg996r/) with [TowerPro MG995](https://www.didacticaselectronicas.com/index.php/elementos-electromecanicos/motores-y-solenoides-1/servomotores-1/servo-estandar-rotacion-continua-mg995-rc-servomotor-engranajes-met%C3%A1licos-detail) as an easily obtainable alternative.

The number of motors may be moved down to 2.

Reasons for selecting these options were that the 18650's were a widely available and easily rechargeable battery with a long life. There are quite a few issues with this battery choice though:
* Poor charging will reduce the battery life significantly
* The voltages do not match the arduino
* The voltages when fully charged are above the recommended voltages for the motors and does burn them out

## New solution

We wish to see if we are able to find a better solution for the power supply of this device to solve these issues.
The motors, micro controller and additional electronic components (excluding all components associated with sensing) may also be replaced if there is a better option for them that works with the new power supply.

### Requirements for arm

* **Holding torque:** Combined stall torque between all motors of >30 kg/cm^3
* **Battery Life:** >8 hours battery life with 2% duty cycle (motors moving 2% of the time)
* **Price:** All motors, microcontroller, battery and other associated components must come to less than ~$200 USD (600.000 COP). Lower price is preferable.
* **Ease of access:** Need to be easily obtainable in Medellin.

### Improvement Ideas

Non lithium rechargeable batteries might be better with lifespan and kWh/kg being the only foreseeable downsides.