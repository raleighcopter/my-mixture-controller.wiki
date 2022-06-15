this fuel conversion method works by installing a small solenoid in a custom housing into the fuel line as close to the carb inlet as possible. a small controller board pulse width modulates the solenoid from fully open to fully closed based on the value of an RCV channel input which allows us to use a replacement curve on our transmitters that is slaved to the throttle position. the result is that we can vary the fuel air mixture across the entire throttle range which allows us to tune our fuel:air ratio to the stoichiometric ratio. this causes our engines to run on gasoline usiong the stock engine carb without any engine modifications (except for installing a sensor and CDI for a 28 BTDC static timing. additionally, we use pressure and temperature data to measure the air density and make corrections usinng the ideal gas law so that once the fuel:air mixture is set, the controller automatically adjusts for changes in air temp and pressure to maintain that stoichiometric ratio.

the result is an engine that, once tumed, will never require tuning again.

here's the solenoid and pressure/temp sensor.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/solenoid_sensor.jpg) 

the system relies on muffler pressure to provide additiona fuel to the engine when it unloads and spins faster at a given throttle setting. it is necessary to include a crap trap between the muffler and the fuel tank to prevent products of combustion which are mainly soot and water from entering the fuel tank where it would clog the small jets in the carb.

here's a typical installation showing the BMP280 sensor on the firewall, the crap trap, and the solenoid housing.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/crap_trap.jpg)
