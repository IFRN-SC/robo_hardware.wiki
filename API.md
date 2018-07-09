## Funções da biblioteca robo_hardware ##

###  [[Funções de configuração | Configuração]]
 ###

```c++ 
void configurar(bool habilitar_garra=true); 
void habilitaTCS34();
void habilitaTCS23();
```

### Funções de leitura de sensores ### 

####  [[Sensores de Refletância |Sensor Refletância]] ####
```c++
int lerSensorDeLinha(int sensor); 
float lerSensorLinhaEsq();
float lerSensorLinhaDir();

```

#### [[Sensores de Cor|Sensor de Cor]] ####

```c++
HSV getHSVEsquerdo(); 
RGB getRGBEsquerdo(); 
HSV getHSVDireito(); 	
RGB getRGBDireito(); 	

```
#### [[ Sensores de Distância | Sensor Sonar ]] ####

```c++
float lerSensorSonarLateral();
float lerSensorSonarFrontal();

```

#### [[ Sensor IMU | Sensor IMU ]] ####


### Funções de Acionamento de Motores ###

#### [[ Motores DC | Acionar Motores ]] ####

```c++
void acionarMotores(float percetualMotorEsquerdo, float percetualMotorDireito);
```

#### [[ Servo Motores | Acionar Servo Motores ]] ####

```c++
void acionarServoGarra1(float angulo);
void acionarServoGarra2(float angulo);
```  
  
## Estruturas ##

```c++
struct RGB{
  int verde;
  int vermelho;
  int azul;

};

struct HSV{
  float h;
  float s;
  float v;
};
  
```