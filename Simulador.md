Nesse caso de uso, vamos usar um simulador online que contém os seguintes equipamentos

Nome	  | Quantidade	 |  Componente
--------- | ------------ | --------------
U1	  | 1	         | Arduino Uno R3
Rpot1	  | 1	         | 250 kΩ Potenciômetro
D1	  | 1	         | Branco LED
R2	  | 1	         | 300 Ω Resistor


Que executaram online na plataforma [tinkercad](https://www.tinkercad.com/things/6bAvtokHRuE)

## Tinkercad

Tinkercad é um programa de modelagem tridimensional online gratuito que roda em um navegador da web, conhecido por sua simplicidade e facilidade de uso.

O projeto que será simulado é um Sensor de Luminosidade do Ambiente

![](https://github.com/hugobandeira/CircuitosLogicos/blob/main/Sensor%20de%20Luminosidade%20do%20Ambiente.png)

Link do projeto 
https://www.tinkercad.com/embed/hKuIteqYXgr

Pino A0 entrada e o pino 9 é saida

Nesse projeto eu vou estar lendo a pino analógico na porta A0, se o A0 for maior que o valor X definido no projeto como 200, ele vai ligar a lampada não vai desligar a lampada. 

Esse valor X pode ir de 0 a 1023, sendo o máximo que o sensor consegue ler

https://github.com/hugobandeira/CircuitosLogicos/blob/main/main.ino