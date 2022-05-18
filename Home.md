# Integrantes
## Juan Carlos Rubio y Diego Bonilla 

# Diagrama de actividades
![diagrama_actividades drawio](https://user-images.githubusercontent.com/48213229/169152758-a74a2055-c1c8-4761-a980-87f187e7c074.png)

# Conexión
![image](https://user-images.githubusercontent.com/48213229/169173322-e83fa010-204d-489d-b73c-943802823cdd.png)


En este montaje el Arduino de la derecha es el maestro y el de la izquierda el esclavo. El maestro se encarga de recibir las señales de temperatura para saber si es mayor o menor a 30°C, el esclavo es aquel que le envía esta señal al maestro. Los pines GND, A4 y A5 se conectan entre si en ambos Arduino. El LED esta conectado al pin 13 del master y el sensor de temperatura TMP36 esta conectado a A0 del esclavo. Por ultimo el Arduino esclavo alimenta la protoboard.

La conexión(i2c) se realizo basándose en el siguiente codigo: https://www.tinkercad.com/things/cQb2Xox0qC9-comunicacion-12c

# Maestro
Este Arduino es el encargado de recibir los datos que envía el Slave, en este caso, si recibe 1 el LED se enciende y si recibe 0 el LED se apaga. El 1 significa que la temperatura es mayor a 30° y 0 significa que la temperatura es menor a 30°.

## Código del Maestro
include <Wire.h>

int led=13;
  
void setup()
{
  Wire.begin(4);                
  Wire.onReceive(receiveEvent); 
  Serial.begin(9600);
  pinMode(led,OUTPUT);
}

void loop()
{
  delay(100);
}

void receiveEvent(int howMany)
{
  int x = Wire.read();    
  Serial.println(x); 
  digitalWrite(led,x);
}

![image](https://user-images.githubusercontent.com/48213229/169173557-c64cefb0-3068-4fd8-8a6d-b449bf07e966.png)


# Esclavo
Este Arduino se encarga de enviar los datos al maestro, mediante analogRead este analiza la temperatura que devuelve el sensor y luego la transforma a grados Celsius(°C). Si la variable que almacena este dato es menor a 30 comienza una trasmisión a través del canal 4 y envía un 0 para que así termine la transmisión. Por el contrario si la variable es mayor a 30 comienza una trasmisión mediante el mismo canal pero esta vez se envía un 1 para que el master encienda el LED, todo esto sucede cada segundo. 

## Código del Esclavo
include <Wire.h>

int baselineTemp = 0;
int celsius = 0;
int temperature=A0;

void setup()
{
  Wire.begin();
  Serial.begin(9600);
  pinMode(temperature,INPUT);
}

int x = 0;

void loop()
{
  baselineTemp = 30;

  celsius = map(((analogRead(temperature) - 20) * 3.04), 0, 1023, -40, 125);
 
  Serial.print(celsius);
  Serial.println(" C, ");
  
  if(celsius < 30){
    Wire.beginTransmission(4); 
    Wire.write(0);                
    Wire.endTransmission(); 
  }

  else{
    Wire.beginTransmission(4); 
    Wire.write(1);                
    Wire.endTransmission(); 
  }

  delay(1000); 
}

![image](https://user-images.githubusercontent.com/48213229/169173509-41e1b37c-1474-4bcc-9f4e-f679e9cd37f8.png)




