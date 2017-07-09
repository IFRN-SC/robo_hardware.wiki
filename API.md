# Funções da biblioteca robo_hardware #

### Funções de configuração ###

 *  [[configurar() | Configuração]]
```c++ 
void configurar(bool habilitar_garra=true); 
```

### Funções de leitura de sensores ###

* [[Sensores de refletância|Sensor Refletância]] 

```c++
int lerSensorDeLinha(int sensor); 
float lerSensorLinhaEsq();
float lerSensorLinhaDir();

```

* [[Sensores de Cor|Sensor de Cor]] 

```c++
HSV getHSVEsquerdo(); 
RGB getRGBEsquerdo(); 
HSV getHSVDireito(); 	
RGB getRGBDireito(); 	

```

	//A funcao para acionar os motores de locomocao do robo
	//A funcao recebe um percentual de tensao do motor esquerdo e direito
	//A funcao so recebe valores que variem de 100 ate -100
void acionarMotores(float percetualMotorEsquerdo, float percetualMotorDireito);

	//funcao para acionar os servomotores
void acionarServoGarra1(float angulo);
void acionarServoGarra2(float angulo);
  
  
  