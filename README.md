ruleta-electrica-
Este proyecto consiste en una ruleta electrónica desarrollada en Tinkercad utilizando un Arduino Uno.

El sistema posee seis LEDs, un pulsador y un buzzer. Mientras el botón permanece presionado, los LEDs se encienden de forma secuencial simulando una ruleta. Cuando el usuario suelta el botón, la ruleta se detiene, suena el buzzer y queda encendido el LED seleccionado.

 Componentes

- Arduino Uno R3
- Protoboard
- 6 LEDs
- 6 resistencias de 220 Ω
- Pulsador
- Buzzer piezoeléctrico
- Cables jumper

 Funcionamiento

1. Se presiona el botón.
2. Los LEDs comienzan a moverse de un extremo al otro.
3. Al soltar el botón:
   - Suena el buzzer.
   - Se apagan todos los LEDs.
   - Queda encendido únicamente el LED donde terminó la ruleta.
 
 Archivo INO
// Pines
int buzzer = 3;
int btn = 2;

int leds[] = {5, 6, 7, 8, 9, 10}; // Nuevo LED en el pin 10

int posicion = 0;
int direccion = 1;

void setup()
{
  for (int i = 0; i < 6; i++)
  {
    pinMode(leds[i], OUTPUT);
  }

  pinMode(btn, INPUT_PULLUP);
  pinMode(buzzer, OUTPUT);
}

void loop()
{
  // Esperar a que se presione el botón
  if (digitalRead(btn) == LOW)
  {
    // Mientras esté presionado, corre la ruleta
    while (digitalRead(btn) == LOW)
    {
      // Apaga todos
      for (int i = 0; i < 6; i++)
      {
        digitalWrite(leds[i], LOW);
      }

      // Enciende el actual
      digitalWrite(leds[posicion], HIGH);

      delay(80);

      posicion += direccion;

      if (posicion >= 5)
      {
        posicion = 5;
        direccion = -1;
      }

      if (posicion <= 0)
      {
        posicion = 0;
        direccion = 1;
      }
    }

    // Se soltó el botón
    tone(buzzer, 1000, 300);

    // Dejar encendido el LED donde cayó
    for (int i = 0; i < 6; i++)
    {
      digitalWrite(leds[i], LOW);
    }

    digitalWrite(leds[posicion], HIGH);

    delay(500);
  }
}

<img width="1432" height="591" alt="image" src="https://github.com/user-attachments/assets/e43ed7ef-f970-4aee-86b5-7b2c52047f57" />
[bom (1).csv](https://github.com/user-attachments/files/30158497/bom.1.csv)
Name,Quantity,Component
"U1",1," Arduino Uno R3"
"D1",1,"Red LED"
"D2",1,"Green LED"
"D3",1,"Yellow LED"
"D4",1,"Orange LED"
"D5",1,"Blue LED"
"S1",1," Pushbutton"
"R1, R2, R3, R4, R5, R6, R7",7,"1 kΩ Resistor"
"PIEZO1",1," Piezo"
"D6",1,"White LED"

