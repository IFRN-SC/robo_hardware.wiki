Para utilizar a funcionalidade da biblioteca robo_hardware, deve-se utilizar as funções abaixo: 

* `void habilitaTCS34()`
* `void habilitaTCS23()`
* `HSV getHSVEsquerdo()`
* `HSV getHSVDireito()`
* `RGB getRGBEsquerdo()`
* `RGB getRGBDireito()`

Com a biblioteca é possível utilizar dois tipos diferentes de sensores de cor:

* TCS34725:

![Sensor de cor TCS34725](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/tcs34725.jpg)

* TCS23

![Sensor de cor TCS230](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/tcs230.jpg) 

Só é possível utilizar um sensor de cada vez. Para isso é necessário chamar a função de habilitação de cada sensor.
Por exemplo, se for necessário utilizar o sensor TCS34725 é necessário antes chamar a função `void habilitaTCS34()`
Portanto, para se utilizar cada sensor será necessário antes chamar as funções de configuração abaixo:

* `void habilitaTCS34()`: Habilita a utilização do sensor tcs34725
* `void habilitaTCS23()`: Habilita a utilização do sensor tcs320

Para realizar a leitura dos sensores será necessário utilizar as funções abaixo:

* `HSV getHSVEsquerdo()`: lê o sensor de cor esquerdo e retornar uma struct com os valores HSV
* `HSV getHSVDireito()`: lê o sensor de cor direito e retornar uma struct com os valores HSV
* `RGB getRGBEsquerdo()`: lê o sensor de cor esquerdo e retorna uma struct com os valores de RGB
* `RGB getRGBDireito()`: lê o sensor de cor direito e retorna uma struct com os valores de RGB

