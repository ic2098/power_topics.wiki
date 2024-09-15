Welcome to the power_topics wiki!
https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841681/Zynq+UltraScale+MPSoC+Power+Advantage+Tool+part+1+-+Introduction+to+the+Power+Advantage+Tool

https://github.com/sparkfunX/Qwiic_Mux_Shield_for_Arduino/blob/master/Firmware/Example1-BasicReadings/Mux_Control.ino

https://ozanagma.medium.com/controlling-power-of-zc702-with-pmbus-26a0f73218dd


https://github.com/AILearnerLi/Ultra96-V2-PMIC-Programming-Update-Procedure
https://github.com/sparkfunX/Qwiic_Mux_Shield_for_Arduino/tree/master/Hardware


![image](https://github.com/user-attachments/assets/49f85907-d759-48f7-b280-ac14a8663a0f)

![image](https://github.com/user-attachments/assets/c8e6aa68-7c30-4cc0-92e9-4dc1525890f8)
Another calculation: 
hex2dec('1334')/2^12
ans = 1.2002 V

I'm using the Nucleo32L031 board connected to a Adafruit TCA9548A 1:8 multiplexer board. I have the board setup properly, Vcc = 3.3, GND, SCA and SCL pins double checked. I have a Sparkfun TMP102 temp sensor board connected to the TCA9548A's port0.

I set the mux channel with:

HAL_StatusTypeDef ret;

uint16_t TCA9548A_ADDR = (0x70 << 1); //default address is 0x70

uint8_t current_buf[3];

channel_buf[0] = 0;

ret = HAL_I2C_Master_Transmit(&hi2c1, TCA9548A_ADDR, channel_buf, 1, 15000); // sets TCA9548A output channel to port 0

ret = OK here

Then I try to communicate with the temp sensor TMP102:

uint16_t SEN_13314_ADDR = (0x48 << 1); // default address is 0x48

uint8_t temp_buf[3];

ret = HAL_I2C_Master_Receive(&hi2c1, SEN_13314_ADDR, temp_buf, 2, 5000);

ret != OK here

I've checked all of the pull-ups are correct. If I connect the TMP102 I2C lines directly to the Nucleo's I2C lines I can read the temperature. I just can't using the mux.

`#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin();
}

void loop() {

  // write MUX 0x71 control register to 0 (disable all busses) 
  Wire.beginTransmission(0x71);
  Wire.write(0);
  Wire.endTransmission();

  // run scan on MUX 0x70  
  for(int i = 0; i < 8; i++) {
    byte busNumber = 1;

    busNumber = busNumber << i;

    Serial.print(F("MUX 0x70 Bus #"));
    Serial.print(i);
    Serial.print(F(" Control register value:"));
    Serial.println(busNumber);

    // write MUX control register 
    Wire.beginTransmission(0x70);
    Wire.write(busNumber);
    Wire.endTransmission();

    scanI2C();
  }

  // write MUX 0x70 control register to 0 (disable all busses) 
  Wire.beginTransmission(0x70);
  Wire.write(0);
  Wire.endTransmission();

  // run scan on MUX 0x71
  for(int i = 0; i < 8; i++) {
    byte busNumber = 1;

    busNumber = busNumber << i;

    Serial.print(F("MUX 0x71 Bus #"));
    Serial.print(i);
    Serial.print(F(" Control register value:"));
    Serial.println(busNumber);

    // write MUX control register 
    Wire.beginTransmission(0x71);
    Wire.write(busNumber);
    Wire.endTransmission();

    scanI2C();
  }

}

void scanI2C()
{
  byte error, address;
  int nDevices;

  Serial.println("Scanning...");

  nDevices = 0;
  for(address = 1; address < 127; address++ ) 
  {
    // The i2c_scanner uses the return value of
    // the Write.endTransmisstion to see if
    // a device did acknowledge to the address.
    Wire.beginTransmission(address);
    error = Wire.endTransmission();

    if (error == 0)
    {
      Serial.print("I2C device found at address 0x");
      if (address<16) 
        Serial.print("0");
      Serial.print(address,HEX);
      Serial.println("  !");

      nDevices++;
    }
    else if (error==4) 
    {
      Serial.print("Unknow error at address 0x");
      if (address<16) 
        Serial.print("0");
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0)
    Serial.println("No I2C devices found\n");
  else
    Serial.println("done\n");

  delay(5000);           // wait 5 seconds for next scan
}`

![image](https://github.com/user-attachments/assets/58206a70-9234-4d60-89f8-7e3eb7747a1b)
![image](https://github.com/user-attachments/assets/b536da6e-a468-4fbb-bb7d-bc3c2ac79642)
![image](https://github.com/user-attachments/assets/b54bffa6-5f79-4e81-90e7-5759f07b3bfc)


![image](https://github.com/user-attachments/assets/be53a6ab-4f18-42db-8fb5-e954c7994412)
![image](https://github.com/user-attachments/assets/4b0f82b0-7829-40dd-bbac-cc5f79c70cee)


