# _** Situación problema: Detección de emisores de alto nivel de ruido urbano.**_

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


## _**Función Setup**_

## _**Funcion Loop**_ 

### **Adquisición de audio en el ESP32:**

### **Filtrado y preparación de las muestras de audio en el ESP32:**

### **Cálculo de la FFT en el ESP32:**

### **Cálculo de los decibeles A en el ESP32:**

### **Publicación en Thingspeak del ESP32:**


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

### **Canal ESP32.**

![image](https://user-images.githubusercontent.com/93226207/205468033-6d9d9c9b-695d-4e98-9cdd-73811c92ffba.png)

Para una mejor visualización de la medición de decibeles se incluye un widget de un tacómetro donde indica los decibeles, a partir de 70 dB está en rojo porque es arriba de la norma y si está arriba de la norma, hace que la Raspberry enciende su micrófono.

![image](https://user-images.githubusercontent.com/93226207/205468050-543adc65-58c0-42a1-a962-e29f7d783d39.png)

### **Canal Raspberry Pi.**

![image](https://user-images.githubusercontent.com/93226207/205467823-5f8dcec6-65b2-44ce-bc44-25a03fd621d5.png)

Si el nivel de los decibeles pasaba los 70 dB se enciende la luz roja.

![image](https://user-images.githubusercontent.com/93226207/205467712-04c285a9-a136-4fe5-9852-e17ed9033cd7.png)



## _**Conclusión**_

***


Este reto nos permitió a través de una red de dispositivos utilizar estratégicamente protocolos de comunicación del internet de las cosas (IoT) y detectar emisión de ruido fuera de la normal. Tanto la Raspberry como el ESP32 fueron capaces de discriminar los sonidos altos usando algoritmos a través de sistemas embebidos empleados al procesamiento de señales (DSP).