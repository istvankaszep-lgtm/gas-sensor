# gas-sensor
I'm making this gas sensor, if it dedect's gas, the buzzer will go off and it will print a warning sign on the lcd desplay. it also print' s the temperature.

# How does it work?
To understant how this works first we need to understant what part is what.

1. the arduino nano: this is the brain, this does all the calculation.
2. the lcd screen: the lcd screen shows a word or what we programt the arduino o show.
3. the gas sensor: this component is a sensor that dedects gas like metal gas and more, and then it sends a signal to the arduino.
4. the Temperature sensor: this is also a sensor, but this one dedects the temperature.
5. the rgb led: this is a led that can ligth up in 3 colors.
6. the resistors: the resistors that limits or resists the flow of electric current so the parts dont burn out.
7. the buzzer: when it gets power it makes a sound, its like a speaker in mini.

Now, how does it work? Its simple, normaly when you power it the arduino nano teels the led to lights up green.
then the tempeture sensor starts to mesure the tempeture and teels the arduino nano, then the arduino nano teels the lcd screen the tempeture and the lcd screen shows it.
If the gas sensor dedects gas like metal gas, it teels the arduino nano and the arduino nano turnes the led to light up red, and teels the buzzer to start biping, and teels the lcd screen to start showing that the gas sensor dedectet gas.

# how to uploade the code.
To upload the code (firmware) you need to download arduino ide, then download this three librarys from the IDE library:
1. LiquidCrystal_I2C (Frank de Brabander)
2. OneWire (Jim Studt / Paul Stoffregen)
3. DallasTemperature (Miles Burton)

4. then uploade the firmware from this repo, and uploade the code to the arduino nano.

5. <table>
  <thead>
    <tr>
      <th>Part</th>
      <th>What it's for</th>
      <th>Qty</th>
      <th>Unit</th>
      <th>Total</th>
      <th>Vendor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MQ6 gas sensor</td>
      <td>Flammable gas detection (LPG, butane, propane)</td>
      <td>1</td>
      <td>$2.71</td>
      <td>$2.71</td>
      <td><a href="https://www.bitmi.ro/products/modul-senzor-de-gaze-mq6-pentru-gpl-butan-si-propan-11216?variant=54036250820945">Bitmi.ro</a></td>
    </tr>
    <tr>
      <td>Temperature sensor</td>
      <td>Ambient temperature measurement (DS18B20)</td>
      <td>1</td>
      <td>$1.25</td>
      <td>$1.25</td>
      <td><a href="https://www.bitmi.ro/products/modul-senzor-digital-de-temperatura-ds18b20-compatibil-arduino-10385?_pos=2&_psq=DS18B20&_psid=3705a4695&_ss=e">Bitmi.ro</a></td>
    </tr>
    <tr>
      <td>Arduino nano</td>
      <td>Microcontroller</td>
      <td>1</td>
      <td>$5.85</td>
      <td>$5.85</td>
      <td><a href="https://www.bitmi.ro/products/placa-de-dezvoltare-compatibila-arduino-nano-v3-ch340g-10360">Bitmi.ro</a></td>
    </tr>
    <tr>
      <td>LCD screen</td>
      <td>Real-time data display (16x2 I2C)</td>
      <td>1</td>
      <td>$5.22</td>
      <td>$5.22</td>
      <td><a href="https://www.bitmi.ro/products/ecran-lcd1602-cu-modul-i2c-iic-10487?variant=54035842302289">Bitmi.ro</a></td>
    </tr>
    <tr>
      <td>Printing Pcb</td>
      <td>Custom PCB manufacturing</td>
      <td>1</td>
      <td>$5.00</td>
      <td>$5.00</td>
      <td><a href="https://www.pcbway.com/">Pcbway.com</a></td>
    </tr>
    <tr>
      <td>Parts subtotal</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>$20.03</td>
      <td>—</td>
    </tr>
    <tr>
      <td>Tax &amp; shipping</td>
      <td>PCB printing, shipping &amp; parts delivery</td>
      <td>—</td>
      <td>—</td>
      <td>$10.78</td>
      <td>—</td>
    </tr>
    <tr>
      <td>Total</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>$30.81</td>
      <td>—</td>
    </tr>
  </tbody>
</table>

  <img width="1896" height="920" alt="gas sensor — Schematic Editor 2026  12  19  20_42_19" src="https://github.com/user-attachments/assets/ec5f9dbe-aab0-4248-91ca-195c407d4b96" />

<img width="1920" height="931" alt="gas sensor — Schematic Editor 2026  10  31  21_25_42" src="https://github.com/user-attachments/assets/2b4b171e-a27a-40a3-9143-b99760b34c20" />
