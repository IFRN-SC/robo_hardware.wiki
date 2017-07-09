# Sensor de Refletância #

Esta funcionalidade é implementada pelas funções:
```
float lerSensorLinhaEsq()
float lerSensorLinhaDir()

```
Com as funções acima é possível obter o valor de refletância. As funções retornam um valor que pode variar de 0.0 até 100.0 . Quanto mais próximo de 100 maior o valor refletido por uma superfície e mais próximo de branco a mesma é. Quando o retorno é mais próximo de 0 é porque houve uma menor reflexão e consequentemente a superfície é mais próxima do preto. 

Abaixo está um código que exemplifica como é feita distinção do que é branco do que é preto no sensor direito.

```c++
#define SEPARACAO_BRANCO_PRETO 45

void loop(){
  if(robo.lerSensorLinhaDir() > SEPARACAO_BRANCO_PRETO){
    Serial.println("Sensor viu branco");
  }
  else{
    Serial.println("Sensor viu preto");
  }
}

```
No código acima é feita uma comparação entre o valor retornado pela função ```lerSensorLinhaDir``` e o valor da contante ```SEPARACAO_BRANCO_PRETO```. Se o valor retornado pela função for maior do que o valor da contante, neste caso 45, significa que o sensor está vendo branco, senão, o sensor está vendo preto. Dentro do if e do else é realizado a impressão de dados na tela do PC através da função [Serial.println()](https://www.youtube.com/watch?v=USqo8GtWUB0). Para mais informações sobre o Serial.println() acessar o [link](https://www.youtube.com/watch?v=USqo8GtWUB0)


### Calibração do Sensor ###

De acordo com o valor retornado pelas funções ```lerSensorLinhaEsq``` e ```lerSensorLinhaDir``` é possível determinar o que é branco e o que é preto. No entanto, de acordo com a variação de luminosidade do ambiente, os valores medidos podem sofrer interferência o que alterará o valor de retorno das funções. Para determinar o que é branco e o que é preto é importante fazer

![cinza_1](https://github.com/lennedy/robo_hardware_doc/blob/master/escala%20de%20cinza%202.gif)

O Sensor de refletância ou sensor seguidor de linha permite que se determine o brilho de uma superfície. Através desse brilho é possível determinar se uma superfície é clara ou escura. Quanto mais clara for uma superfície mais ela refletirá e desta forma é possível diferenciar o que é branco do que é preto.

### Conexão do Sensor com o Arduino ###