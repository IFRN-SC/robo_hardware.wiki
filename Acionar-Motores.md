# Acionar motores #

Esta funcionalidade da biblioteca robo_hardware foi implementada pela função:

`void acionarMotores(float MotorEsq, float MotorDir)`

Com a função acima é possível acionar até dois motores DC. A velocidade de rotação é determinada através das variáveis MotorEsq e MotorDir. Essas variáveis aceitam valores reais de -100 até 100. Por exemplo, se enviarmos para a função os valores 60 para o MotorEsq e 0 para o motor MotorDir significa que o motor esquerdo deve girar a 60% de sua velocidade e que o motor direito deverá ficar parado.

| MotorEsq      | MotorDir      | Explicação |
| ------------- | ------------- | ------------- |
| 50            | 0             | Motor direito parado e motor esquerdo movendo-se com 50% da velocidade máxima |
| -50           | 0             | Motor direito parado e motor esquerdo movendo-se com 50% da velocidade máxima em sentido contrário
| 0             | 30             | Motor esquerdo parado e motor direito movendo-se com 30% da velocidade máxima
| 0             | -30            | Motor direito parado e motor esquerdo movendo-se com 30% da velocidade máxima em sentido contrário

## Conexão dos motores ao Arduino ## 

Na figura abaixo é possível observar como deve ser feita a ligação dos motores com o Arduino.

![teste](https://github.com/lennedy/robo_hardware_doc/blob/master/arduino%20motor.jpg)

## Exemplo de utilização ## 

Segue um exemplo de utilização da função acionarMotores:
[Ligar Motores](https://github.com/lennedy/robo_hardware/blob/master/examples/LigarMotor/LigarMotor.ino)