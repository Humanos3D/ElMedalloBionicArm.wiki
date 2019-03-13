## Current Solution

Current using 2x [18650 batteries](https://suconel.com/nueva3/tienda/bateria-recargable-3-7v-4000mah-con-circuito-de-proteccion-de-descarga/) in series along with a [L7805](https://co.mouser.com/ProductDetail/STMicroelectronics/L7805CV?qs=9NrABl3fj%2FqplZAHiYUxWg%3D%3D) chip for voltage drop.

Reasons for selecting these options were that the 18650's were widely available and easily rechargeable battery with a long life. There are quite a few issues with this battery choice though:
* Poor charging will reduce the battery life significantly
* The voltages do not match the arduino
* The voltages when fully charged are above the recommended voltages for the motors and does burn them out

## Requirements for new solution


## Improvement Ideas

Non lithium rechargeable batteries might be better with lifespan and kWh/kg being the only foreseeable downsides.

