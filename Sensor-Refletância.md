# Sensor de Refletância #

Esta funcionalidade é implementada pelas funções:
```
float lerSensorLinhaEsq()
float lerSensorLinhaDir()

```
Com as funções acima é possível obter o valor de refletância. As funções retornam um valor que pode variar de 0.0 até 100.0 . Quanto mais próximo de 100 maior o valor refletido por uma superfície e mais próximo de branco a superfície deve ser. 

### Calibração do Sensor ###

De acordo com o valor retornado pelas funções ```lerSensorLinhaEsq``` e ```lerSensorLinhaDir``` é possível determinar o que é branco e o que é preto. No entanto, de acordo com a variação de luminosidade do ambiente, os valores medidos podem sofrer interferência o que alterará o valor de retorno das funções.

![cinza_0](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza_0.jpg)
![cinza_1](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza_1.jpg) 
![cinza_2](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza_2.jpg)
![cinza_3](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza_3.jpg)
![cinza_4](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza_4.jpg)

O Sensor de refletância ou sensor seguidor de linha permite que se determine o brilho de uma superfície. Através desse brilho é possível determinar se uma superfície é clara ou escura. Quanto mais clara for uma superfície mais ela refletirá e desta forma é possível diferenciar o que é branco do que é preto.

### Conexão do Sensor com o Arduino ###