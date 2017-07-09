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

O Sensor de refletância ou sensor seguidor de linha permite que se determine o brilho de uma superfície. Através desse brilho é possível determinar se uma superfície é clara ou escura. Quanto mais clara for uma superfície mais ela refletirá e desta forma é possível diferenciar o que é branco do que é preto.
Para mais informações sobre esse sensor acessar: [link1](https://totalarduino.wordpress.com/2015/05/24/detectando-uma-linha-na-superficie-com-o-sensor-de-refletancia-9/)

### Conexão do Sensor com o Arduino ###

Atualmente o laboratório de robótica possui dois tipos diferentes de sensores tcrt5000 um já montado em uma placa de circuito impresso assim como também somente os LEDs emissor e receptor infravermelho. Na figura abaixo é possível observar como duas placas com os sensores tcrt5000 são conectadas ao Arduino UNO. O sensor deve ter o seu pino analógico A0 conectado no Arduino nas portas A0 e A1 como pode ser visto na figura abaixo. Além disso, o sensor tem o pino GND conectado no pino GND do Arduino e o Vcc conectado ao pino 5V do Arduino.

![TCRT5000](https://github.com/lennedy/robo_hardware_doc/blob/master/TCRT5000_unopng.png)
### Conexão do Sensor com o Arduino ###
