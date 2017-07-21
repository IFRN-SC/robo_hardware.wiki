# Sensor de Sonar #

Esta funcionalidade da biblioteca robo_hardware é implementada pela função:

`float lerSensorSonarLateral()`

`float lerSensorSonarFrontal()`

Com as funções acima é possível determinar qual a distância entre um obstáculo e os sensores. Cada chamada da função retorna um valor equivalente a distância, o valor retornado como pode ser visto na declaração da função é um `float`. Se um objeto estiver a distância de 30 cm o valor retornado é 30. O valor retornado por essa função é sempre dado em cm.

## Conexão dos sonares com o Arduino ## 

Os sonares devem ser conectados de acordo com o que a figura abaixo exibe


