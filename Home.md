
# Reporte final.
 ### Instituto Tecnológico y de Estudios Superiores de Monterrey


### Análisis de sistemas de control (Gpo 101)

### Evidencia 1

Autores: 
* Josué Aldemar Garduño Gómez | A01733320
* Jesús Alejandro Gómez Bautista | A01736171
* Abraham Ortiz Castro | A01736196
* Alan Iván Flores Juárez | A01736001
* Ulises Hernández Hernández | A01735823


Profesor: 
* Roberto Rafael Flores Quintero.
* Hugo Gustavo González Hernández

Viernes 8 de Septiembre de 2023

Semestre (5) Ago-Dic 2023 
Campus Puebla

## Introducción.
Lo que se busca obtener al concluir este reto, es tener un sistema el cual ayude al cultivo de los tomates del socio formador CATEC. Siendo más específicos, el equipo propuso un sistema métrico bidireccional de ambientes controlados. En donde se va a tener un riel en donde va a estar colgado un robot y este se desplazará por todo el invernadero de los jitomates. El robot antes mencionado será capaz de tomar las variables físicas de temperatura, humedad y radiación. Estas variables serán censadas en diferentes alturas y áreas del invernadero, todo esto para hacer que la planta se encuentre en estados óptimos.
Lo que se busca resolver específicamente con este proyecto, es generar más kilos de jitomate con menos agua, esto principalmente porque de esta manera se tendrá un proceso más óptimo, pero de la misma tendrá una reacción positiva en el medio ambiente; queda claro que mientras mejores sean las condiciones de una planta, ésta necesitará de menos agua, esto porque la planta estará en mejor estado de salud.
Materiales utilizados.

![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/d074c3e3-8e25-40cf-ac56-b225dbb17b68)


Prototipo.
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/752d1f63-048d-43b7-a71d-bd7210155b0a)
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/ea6d769a-d269-4f2e-97d8-ce9fb9214cd7)


Lo que se puede observar en este prototipo, es que se realizaron dos grandes secciones, la primera es el tornillo sin fin, el cual será el encargado de los movimientos en el eje de “x” y de “y”, aunque por las limitaciones solamente se realizó en un eje. La segunda sección es el motor que se encuentra conectado a la polea, el cual se encargará de que bajen y suban los sensores.

![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/4fce31db-32ff-4b36-96dc-eea8669af56e)

![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/6c55de81-e4d9-4d2a-9f4c-8c05f630b9b9)

De la misma manera se tiene un ESP32 y un dht11 en el cual se hace una muestra de cómo se recolectarán los datos censados.

## Caracterización.

![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/9a06ad9b-863a-4b5e-a173-953edae74c34)
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/8cfbd9ad-9eee-413b-8e18-cd92171017a8)


En este caso se ha medido la distancia que representa el sensor respecto al PWM, el cual da la gráfica y nos da una ecuación característica de tercer orden con un buen valor de r al cuadrado.
## Función de transferencia.
Se conocía que la distancia mínima que se deseaba del piso era de 0.05 metros, de la misma manera que se tardaba 4.3 segundos llegar del punto máximo al mínimo, de esta manera se obtiene que la velocidad media es de 0.1163 m/s
Se supone un sistema lineal invariante en el tiempo, por lo tanto.

De esta señal lo que se debe de sacar es la transformada de Laplace, quedando de la siguiente manera.
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/6329d12b-c95c-4242-8d97-0d4f73312b83)


En este caso se tiene una s al cuadrado, sería la parte de la salida, pero se puede observar que hace falta una entrada, por lo tanto se tendrá que una s lineal será la distancia, por propiedades básicas de las derivadas, por lo tanto se tiene la siguiente entrada.
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/74752ef6-7b2b-4437-b078-f9fccd96a5fb)


Lo único que resta es hacer un poco de matemáticas y queda de la siguiente manera la función de transferencia.
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/2cb9907a-b347-4b66-9519-c3a1cf802e26)

## PID.
Para poder realizar el PID este se adaptó de una manera heurística. En donde los resultados fueron los siguientes.
 
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/ea458d63-0830-44c2-a97b-eb1e8a5cb196)
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/79c74919-b369-4b88-81e7-8f4d346113bb)
![image](https://github.com/AIF31/sistema-bidireccional-de-ambientes-controlados/assets/127231224/c594bdc4-25e5-458b-a845-b1bb2a76d4fa)


## Resultado final.

Favor de ingresar al siguiente [link](https://www.canva.com/design/DAFt4BG2Kng/-ZdekxAuU5LWf_6K1AQNRw/edit?utm_content=DAFt4BG2Kng&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) en donde se muestra el funcionamiento del prototipo.


## Bibliografías.
alldatasheet.es. (2023). SRD-05VDC-SL-C Datasheet(1/2 Pages) SONGLERELAY | Switching capacity available by 10A in spite of small size design for highdensity P.C. board mounting technique. Alldatasheet.es. https://html.alldatasheet.es/html-pdf/1132639/SONGLERELAY/SRD-05VDC-SL-C/853/1/SRD-05VDC-SL-C.html
G. Hernández  Hugo Gustavo, Sistemas de control en tiempo continuo y discreto, 1st ed., vol. 1. Editorial digital del Tecnológico de Monterrey, 2015, pp.6--17.
Xukyo. (2021). Controle varios motores con el Motor Shield V1 y Arduino. AranaCorp. https://www.aranacorp.com/es/controle-varios-motores-con-el-motor-shield-v1-y-arduino/


‌







