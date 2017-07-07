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

De forma geral, motores consomem mais corrente do que as portas digitais de um arduino podem fornecer, por causa disso, ao ligar um motor diretamente nas portas digitais do arduino pode ser que motor não consiga ser acionado. Para contornar esse problema nos podemos ligar o arduino com um circuito amplificador de corrente como uma ponte h e só depois realizar a ligação com os motores. 
No laboratório de robótica do IFRN campus santa cruz, atualmente, nos temos disponíveis dois tipos de ponte H: [L298](http://blog.vidadesilicio.com.br/arduino/modulo-ponte-h-l298n-arduino/) e a HG768. 
Para mais informações sobre o funcionamento da ponte H L298 consultar este [link](http://blog.vidadesilicio.com.br/arduino/modulo-ponte-h-l298n-arduino/) ou este [link2](http://blog.filipeflop.com/motores-e-servos/motor-dc-arduino-ponte-h-l298n.html)

Na figura abaixo é possível observar como deve ser feita a ligação dos motores com o Arduino utilizando uma ponte H L298.

![teste](http://blog.vidadesilicio.com.br/wp-content/uploads/2015/01/Ponte-H-11.png)

## Exemplo de utilização ## 

Segue um exemplo de utilização da função acionarMotores:
[Ligar Motores](https://github.com/lennedy/robo_hardware/blob/master/examples/LigarMotor/LigarMotor.ino)