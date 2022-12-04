# _**Situación problema: Detección de emisores de alto nivel de ruido urbano.**_

**Integrantes**

José Ángel Ramírez Ramírez | A01735529

Fredy Yahir Canseco Santos | A01735589

Daniel Ruán Aguilar |  A01731921

Antonio Silva Martínez | A01173663


##  _**Introducción**_
***

Exponerse mucho tiempo a niveles de ruido altísimos, perjudican la calidad de vida. Las consecuencias negativas de la contaminación auditiva afectan directamente la salud. Por lo tanto es importante detectar las fuentes que excedan el estándar internacional y eliminarlas. En el desarrollo de esta situación problema se plantea un escenario ideal para el diagnóstico de contaminación auditiva con la creación de una red de sensores que sea capaz de entregar datos en largos periodos a través de una plataforma virtual.

## _**Objetivo**_

***

Por lo tanto el objetivo de este reto es diseñar un detector de ruido urbano empleando redes de sensores y técnicas multiagente y de esta manera darle seguimiento a la fuente de ruido, para esto se emplearan técnicas de cómputo en paralelo en la computadora que recibe la información de los sonidos, con el propósito de obtener predicciones de ruta en el menor tiempo posible.

## _**Programación de medidor de decibeles en ESP32 - Arduino IDE**_

***
Como primer paso definimos las librerias (wifi, Thingspeak, microfono), ademas de agregar los headers a usar (filtro IIR, FFT)

```c
//Wifi
#include <esp_wpa2.h>
#include <WiFi.h>
//Thingspeak
#include "ThingSpeak.h"
//Microfono
#include <driver/i2s.h>
//Filtro IIR
#include "simpleDSP.h"
//FFT header
#include "FFT.h"

```

Se declaran las credenciales del wifi y se inicializa el cliente wifi, 
```c
const char* ssid = "Tec";
#define EAP_IDENTITY "Correo"
#define EAP_PASSWORD "Contraseña"

WiFiClient  client;
```

Se declaran las credenciales de ThingSpeak
```c
unsigned long channelID = 1950129;
unsigned long myChannelNumber = 2;
const char * myWriteAPIKey = "K6URTH7F4A6WP3A5";
const char * myReadAPIKey = "41NCFI06BYF32RTQ";
```

Se configura el micrófono y se crean los arreglos para las muestras


```c
// don't mess around with this
i2s_config_t i2s_config = {
  .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
  .sample_rate = SAMPLE_RATE,
  .bits_per_sample = I2S_BITS_PER_SAMPLE_32BIT,
  .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
  .communication_format = I2S_COMM_FORMAT_I2S,
  .intr_alloc_flags = ESP_INTR_FLAG_LEVEL1,
  .dma_buf_count = 4,
  .dma_buf_len = 1024,
  .use_apll = false,
  .tx_desc_auto_clear = false,
  .fixed_mclk = 0
};

// and don't mess around with this
i2s_pin_config_t i2s_mic_pins = {
  .bck_io_num = I2S_MIC_SERIAL_CLOCK,
  .ws_io_num = I2S_MIC_LEFT_RIGHT_CLOCK,
  .data_out_num = I2S_PIN_NO_CHANGE,
  .data_in_num = I2S_MIC_SERIAL_DATA
};

int32_t raw_samples[SAMPLE_BUFFER_SIZE];            
float muestras_anteriores[SAMPLE_BUFFER_SIZE];
float muestras_actuales[SAMPLE_BUFFER_SIZE];
float muestras_completas[SAMPLE_BUFFER_SIZE];

```

Se declaran los coefientes A y B obtenidos mediante las función adsgn() pasándole como parámetro la frecuencia de muestreo (8000Hz)
```c
float coefB[7] =
{
  0.6306,
  -1.2612,
  -0.6306,
  2.5225,
  -0.6306,
  -1.2612,
  0.6306
};


float coefA[7] =
{
  1,
  -2.1285,
  0.2949,
  1.8242,
  -0.8057,
  -0.3947,
  0.2099
};

```
Se crea, un objeto tipo IIR, que es nuestro 
```c
IIR iir1;
```

Se declaran los buffers para la fft
```c
float fft_input[SAMPLE_BUFFER_SIZE];
float fft_output[SAMPLE_BUFFER_SIZE];
```
declaración de variables de tiempo que nos permiten que los datos se envíen cada 30 segundos a ThingSpeak
```c
unsigned long lastTime = 0;
unsigned long timerDelay = 30000;
```




## _**Función Setup**_

Se inicializa el puerto serial
```c
Serial.begin(115200);
```

Se conecta a wifi
```c
WiFi.disconnect(true);
  WiFi.mode(WIFI_STA);   //init wifi mode
  Serial.printf("Connecting to WiFi: %s ", ssid);
  //esp_wifi_sta_wpa2_ent_set_ca_cert((uint8_t *)incommon_ca, strlen(incommon_ca) + 1);
  esp_wifi_sta_wpa2_ent_set_identity((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
  esp_wifi_sta_wpa2_ent_set_username((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
  esp_wifi_sta_wpa2_ent_set_password((uint8_t *)EAP_PASSWORD, strlen(EAP_PASSWORD));
  //esp_wifi_sta_wpa2_ent_enable();
  esp_wpa2_config_t configW = WPA2_CONFIG_INIT_DEFAULT();
  esp_wifi_sta_wpa2_ent_enable(&configW);
  // WPA2 enterprise magic ends here
  WiFi.begin(ssid);

  while (WiFi.status() != WL_CONNECTED)
  {
    Serial.print(".");
    delay(300);
  }
  Serial.println();
  Serial.print("Connected with IP: ");
  Serial.println(WiFi.localIP());
  Serial.println();
```

Se inicializa el micrófono
```c
i2s_driver_install(I2S_NUM_0, &i2s_config, 0, NULL);
i2s_set_pin(I2S_NUM_0, &i2s_mic_pins);
```

Llenamos nuestro arreglo de muestras anteriores con ceros
```c
for (int a = 0; a < 1024; a++)
  {
    muestras_anteriores[a] = 0;
  }

```

inicializamos Thigspeak en nuestra placa
```c
  ThingSpeak.begin(client);
```


## _**Funcion Loop**_ 

### **Adquisición de audio en el ESP32:**

En esta parte del código leemos las muestras que entrega el micrófono, se inicializa el filtro IIR y la FFT con los parámetros deseados. 
```c 
void loop()
{
  //Se leen las muestras del microfono
  size_t bytes_read = 0;
  i2s_read(I2S_NUM_0, raw_samples, sizeof(int8_t) * SAMPLE_BUFFER_SIZE, &bytes_read, portMAX_DELAY);
  int samples_read = bytes_read / sizeof(int8_t);

  //Se inicializa el filtro IIR
  iirInit(&iir1, 7, coefB, 7, coefA);

  //Se inicializa la FFT
  fft_config_t *real_fft_plan = fft_init(SAMPLE_BUFFER_SIZE, FFT_REAL, FFT_FORWARD, fft_input, fft_output);
```

### **Filtrado y preparación de las muestras de audio en el ESP32:**

Posteriormente en el siguiente ciclo for aplicamos el filtro IIR a las muestras de audio y tal como sucedió en el archivo original de MATLAB, juntamos las muestras de la mitad las lecturas actuales y anteriores, estas mismas muestras se guardan en un segundo arreglo que posteriormente utilizaremos para aplicar la FFT.

```c 
for (int b = 0; b < 2048; b++)
  {
    //Se aplica el filtro a las muestras del microfono
    muestras_actuales[b] =  iirFilt(&iir1, raw_samples[b] / 16777216);
    if (b < 1024)
    {
      muestras_completas[b] = muestras_anteriores[b + 1024];
    }
    else {
      muestras_completas[b] = raw_samples[b - 1024];
    }
    muestras_anteriores[b] = raw_samples[b];   // Se pasan las muestras actuales a muestras anteriores
    real_fft_plan->input[b] = muestras_completas[b]; //Se llena el bufer de entrada de la FFT con todas la muestras
  }
```

### **Cálculo de la FFT en el ESP32:**

Esta línea de código ejecuta la FFT al arreglo de muestras actuales y anteriores que anteriormente explicamos.
```c 
 fft_execute(real_fft_plan);
```

### **Cálculo de los decibeles A en el ESP32:**

Mediante un ciclo for recorremos el arreglo resultante donde anteriormente aplicamos la FFT, esto con la finalidad de solamente obtener la magnitud dentro de cada subíndice del arreglo, puesto que tenemos un número complejo. Posteriormente fuera del ciclo se sigue la fórmula para calcular los decibeles A. Por último se imprimen los valores de dBA en el puerto serial.
```c
float suma = 0;
  for (int k = 1 ; k < real_fft_plan->size / 2 ; k++)
  {
    /*The real part of a magnitude at a frequency is followed by the corresponding imaginary part in the output*/
    float mag = sqrt(pow(real_fft_plan->output[2 * k], 2) + pow(real_fft_plan->output[2 * k + 1], 2)) / 1;
    suma = suma + pow(mag, 2);
  }

  //Se calculan los Decibeles

  //suma = suma / 1;
  float p = ((float)1 / (SAMPLE_BUFFER_SIZE / 2)) * suma;
  float dba = 10 * log(p) + 55;
  dba -= 370;
  if (dba >= 40 && dba <= 50 || dba >= 60 && dba <= 80 || dba >= 90 && dba <= 110) 
  {
    if (dba > 30 && dba < 40)
    {
      dba = dba + 8;
    }
    Serial.println(dba, 3);
  }

  fft_destroy(real_fft_plan);
  delay(500);
```

### **Publicación en Thingspeak del ESP32:**

Publicamos en ThingSpeak solo si las lecturas que tenemos en Decibeles son mayores a 70 dBA y cuando ya han pasado 30 segundos, lo cual nos indica que se está leyendo un valor fuera de la norma que puede afectar la salud de los humanos.
```c
 // Se escribe a ThingSpeak
  if ((millis() - lastTime) > timerDelay && dba > 70)
  {
    float x = ThingSpeak.writeField(myChannelNumber, 2, dba, myWriteAPIKey);

    if (x == 200)
    {
      Serial.println("Channel update successful.");
    }
    else
    {
      Serial.println("Problem updating channel. HTTP error code " + String(x));
    }
    lastTime = millis();
  }
}
```

## _**Programación de medidor de decibeles en MATLAB - Simulink**_

***

###  **Configuración y adquisición de audio en Simulink:**
![imagen](https://user-images.githubusercontent.com/57539193/205351078-f62aeda9-80b2-4d9f-ae10-c9f035fc9939.png)
![imagen](https://user-images.githubusercontent.com/57539193/205351277-8297917c-9f9b-4d14-a79d-80c32a191c1f.png)


![image](https://user-images.githubusercontent.com/93226207/205191354-83b87abf-393a-492e-8852-317dfe7bef4c.png)

Recopila del micrófono datos enteros de 16 bits y se convierten a "double" con el número más cercano.
Se guarda en un canal de audio, con una frecuencia de muestra de 44100 y como se captura de medio segundo se usa 22050 por frame.

### **Filtrado y preparación de las muestras de audio en Simulink:**

![image](https://user-images.githubusercontent.com/93226207/205169657-b2bfa6bd-1bd0-4c41-8aaa-340d4cae1e93.png)

Para el filtrado se usa A-weighting, un filtro pasa bandas diseñado para simular el volumen percibido de los tonos de bajo nivel con la frecuencia y de esta manera preparar la señal de audio en dBA.

![image](https://user-images.githubusercontent.com/93226207/205172015-1213e79b-9048-4674-8bc1-2788237ce4ef.png)

Para preparar las muestras de audios forma una señal discreta con la mitad de las muestras de la señal de audio previa y la mitad de las muestras de la señal de audio actual, para lograr esto se ocupa los operadores demux y mux para separar y unir las muestras respectivamente

### **Cálculo de la FFT en Simulink:**

![image](https://user-images.githubusercontent.com/93226207/205172533-ff97295c-977c-4c27-88b2-d2930ec27372.png)

Primero se debe incluir una ventana de Kaiser del mismo tamaño que el número de muestras de una señal de audio y se usa el valor de 𝛃 igual a 5.

![image](https://user-images.githubusercontent.com/93226207/205173601-9101703a-e845-4491-9441-4dfe09381389.png)

Posteriormente se aplica la FFT de 32768 puntos a la señal enventanada.

### **Cálculo de los decibeles:**

Continuando, se usa la siguiente fórmula.

![image](https://user-images.githubusercontent.com/93226207/205175279-0bdd1a98-c40b-4d0f-a0af-af89a0aa1fe6.png)

Donde P(x) es

![image](https://user-images.githubusercontent.com/93226207/205177118-93c5143a-9c34-46ca-892f-2e2ba4d85e7d.png)

Esta fórmula se recrea en simulink, las N muestras son numeradas desde 1 
hasta N. Se usan estas muestras para el cálculo de los dBA: la sumatoria de la división de 1 entre 32768 por el logaritmo base 10 multiplicado por 10 y sumando la constante K, la cual varía para calibrar el micrófono.

![image](https://user-images.githubusercontent.com/93226207/205176779-c1c43ee7-7f1f-410f-8eea-7102ddb15b8d.png)
 
Para finalmente mostrar los decibeles en el display y configurar el canal en Thingspeak para mandar los datos.

![imagen](https://user-images.githubusercontent.com/57539193/205352827-ef36a47f-fb8f-4a3b-a25a-6f7189cb5e38.png)

![imagen](https://user-images.githubusercontent.com/57539193/205361159-bfa725ed-c262-4ce2-940b-52c36d5e7e1e.png)

![imagen](https://user-images.githubusercontent.com/57539193/205361392-b6e80dad-672c-4b4c-8349-4642ac7c939b.png)

Todo este diagrama se insertó en un sub-sistema para que se active únicamente si el ESP32 manda una alerta por un valor alto de decibeles.
Para declarar la condición de ejecutarse sólo cuando haya un ruido mayor a 70 dB se utilizó un if y un switch.

![image](https://user-images.githubusercontent.com/93226207/205467461-91ca3596-2b98-487d-86b7-9d6b2a7a1b85.png)

Según el estatus de los decibeles, muestra un mensaje.





## _**ThingkSpeak**_

***
Se crearon 2 canales en ThingSpeak, uno para la publicación de decibeles de cada dispositivo (esp32 y rapsberry), cabe destacar que la raspberry leerá los valores del canal del esp32

![image](https://user-images.githubusercontent.com/93226207/205468033-6d9d9c9b-695d-4e98-9cdd-73811c92ffba.png)

### **Canal ESP32.**



Para una mejor visualización de la medición de decibeles se incluye un widget de un tacómetro donde indica los decibeles, a partir de 70 dB está en rojo porque es arriba de la norma.

![image](https://user-images.githubusercontent.com/93226207/205468050-543adc65-58c0-42a1-a962-e29f7d783d39.png)

### **Canal Raspberry Pi.**

Cuando la raspbery leía valores mayores a 70 del canal del esp 32, abría su micrófono y leía por si misma los decibeles y publicaba el valor leido en este canal, si el valor que leía era mayor a 70 encendía el led rojo

![image](https://user-images.githubusercontent.com/93226207/205467712-04c285a9-a136-4fe5-9852-e17ed9033cd7.png)



## _**Conclusión**_

***


Este reto nos permitió a través de una red de dispositivos utilizar estratégicamente protocolos de comunicación del internet de las cosas (IoT) y detectar emisión de ruido fuera de la norma (70 dBA). Tanto la Raspberry como el ESP32 fueron capaces de discriminar los sonidos altos usando algoritmos a través de sistemas embebidos empleados al procesamiento de señales (DSP). Fuimos capaces de aplicar los conocimientos vistos en el curso para integrar todo como un conjunto de la solución, lo cual se traduce en que las competencias requeridas fueron desarrolladas con éxito.