# Sensor de Cor

## Sistema de cores

Para realizar a leitura dos sensores de cor é necessário que se entenda que existe um sistema de cores que tem por objetivo representar as cores. O principal padrão de cor utilizado é chamado de RGB (Red, Green e Blue) que representa a cor através de 3 cores: o vermelho, o verde e o azul. Com as variações dessas 3 cores é possível representar a leitura de quaisquer cores.   

Além do padrão RGB também é útil o padrão HSV.

1. Matiz (H): Representa a cor com valores de 0º até 360º
2. Saturação (S): Representa a pureza da cor com valores de 0 até 100
3. Brilho (V): Representa o brilho de cor com valores de 0 até 100

O principal uso do HSV é na detecção de objetos, características e segmentação de imagens.

Segue o link para ler mais informações sobre [HSV](https://pt.wikipedia.org/wiki/HSV) e [RGB](https://pt.wikipedia.org/wiki/RGB)

## A Biblioteca

Para utilização da biblioteca é necessário recuperar os valores lidos no sensor de cor, para tanto, 

A biblioteca pode retornar valores do tipo HSV e RGB e para isso foram criadas duas structs para se retornar os valores nesses formatos.

* HSV
```c++
  struct HSV{
    float h;
    double s;
    float v;
  };
```

* RGB

```c++
  struct RGB{
    int verde;
    int vermelho;
    int azul;
  };
```

Com a biblioteca é possível utilizar dois tipos diferentes de sensores de cor:


TCS34725  | TCS230
--------- | ------
![Sensor de cor TCS34725](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/tcs34725_2.jpg)  | ![Sensor de cor TCS230](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/tcs230_2.jpg) 

Só é possível utilizar um sensor de cada vez. Para isso é necessário chamar a função de habilitação de cada sensor.
Por exemplo, se for necessário utilizar o sensor TCS34725 é necessário antes chamar a função `void habilitaTCS34()`
Portanto, para se utilizar cada sensor será necessário antes chamar as funções de configuração abaixo:

* `void habilitaTCS34()`: Habilita a utilização do sensor tcs34725
* `void habilitaTCS23()`: Habilita a utilização do sensor tcs230

Para realizar a leitura dos sensores será necessário utilizar as funções abaixo:

* `HSV getHSVEsquerdo()`: lê o sensor de cor esquerdo e retornar uma struct com os valores HSV
* `HSV getHSVDireito()`: lê o sensor de cor direito e retornar uma struct com os valores HSV
* `RGB getRGBEsquerdo()`: lê o sensor de cor esquerdo e retorna uma struct com os valores de RGB
* `RGB getRGBDireito()`: lê o sensor de cor direito e retorna uma struct com os valores de RGB

## Conexão do Sensor com o Arduino

* tcs34725

![Conexão do arduino com sensor de cor tcs34725](https://github.com/IFRN-SC/robo_hardware_doc/blob/master/arduinio_tcs34725_2.jpg)

## Exemplo de Utilização

O exemplo abaixo é feito para exibir os valores de vermelho (R), verde (V) e azul (B) adquirido pelos sensor esquerdo. Esse exemplo é feito para utilizar o sensor tcs34725.

```c++
#include <robo_hardware.h>
#include <Servo.h>

void setup(){
  robo.configuracao(false);
  robo.habilitaTCS34();
  Serial.begin(9600);
}

void loop(){
  RGB cor;

  cor = robo.getRGBEsquerdo();

  Serial.print("Vermelho, Verde, Azul: \t");
  Serial.print(cor.vermelho);
  Serial.print("\t");
  Serial.print(cor.verde);
  Serial.print("\t");
  Serial.print(cor.azul);
  Serial.println();

  delay(500);
}
```

Nas duas primeiras linhas do código são adicionadas duas bibliotecas robo_hardware.h e Servo.h estas duas bibliotecas são utilizadas pelo objeto robo. Nas linhas seguintes, dentro da função setup, está o comando robo.configurar(false) que é utilizado para realizar as configurações iniciais do objeto robo. Ainda dentro da função setup é realizada a configuração do sensor de cor habilitando-o para utilizar o sensor de cor tcs34725. No fim da função setup é feita a configuração da comunicação Serial.

Dentro do loop é declarado uma struct que guarda as 3 variáveis de cor: vermelho, verde e azul. Na linha seguinte é realizada a leitura do sensor de cor e o valor da leitura é armazenado dentro do objeto cor. Nas linhas seguintes é feita a impressão pela porta serial dos valores vermelho, verde e azul. Por fim é chamada função delay() para fará o código ficar parado por meio segundo.  