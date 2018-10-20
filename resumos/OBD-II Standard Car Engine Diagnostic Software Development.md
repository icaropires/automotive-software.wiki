###### Indonesia (2014)
###### *ECU nesse artigo se refere a Engine Control Unit

## Introdução
* A ECU otimiza o uso do carro de acordo com os dados dos sensores

* A existência de ECUs significa que as oficinas independentes não conseguiriam consertar o carro sem o auxílio das montadoras
	* Isso só não acontece graças a regulamentações
	* Essa regulamentação se dá na forma de protocolos padrões de comunicação
## On-Board Diagonostic (OBD II)
### Padrões de comunicação padrão
* Existem 5 principais protocolos
	* J1850 PWM 
	* J1850 VPW 
	* ISO 9141-2 
	* ISO 14230 (KWP 2000) 
	* ISO 15765-4 – CAN (Controller Area Network) 

* ELM327
	* Implementação em hardware dos protocolos de comunicação padrões mais popular
	* Traduz os sinais de comunicação do OBDII em dados em texto
		* esses sinais são lidos via porta serial RS232

### PID
* Parameters ID (PIDs)
	* comandos usados para se comunicar com a ECU
	* o PID identifica o que vai ser solicitado a ECU
	* o PID é enviado e então é retornado o que foi pedido
	* existem 9 modos de operação da ECU, cada um referente a alguma coisa
		(Em alguns lugares dizem ser 10 modos e na verdade a partir de 2002 são chamados de serviços de diagnóstico)
		* Mode 1: give current real-time engine data.
		* Mode 2: give fault information detected on the engine.
		* Mode 3: DTCs that ECU currently stores.
		* Mode 4: send a command to the ECU to clear all DTCs and turn off the Malfunction Indicator Lamp (MIL) if it is on.
		* Mode 5: test results from oxygen sensor monitoring.
		* Mode 6: other sensors test result.
		* Mode 7: pending DTCs.
		* Mode 8: control operation of on-board system.
		* Mode 9: engine VIN (Vehicle Identification Number)

* As fabricantes nem sempre implementam todos os PIDs
	* Isso varia de acordo com as necessidades da fabricante
	* O OBDII não impõe uma implementação mínima
	* As fabricantes podem ter PIDs específicos
	* Desenvolvedores independentes devem implementar uma checagem pelos PIDs disponíveis, porque embora haja um comando para isso, a empresa pode não implementá-lo

### DTCs
* Diagonostic Trouble Codes (DTCs)
	* Possue 4 tipos de mensagem
		* Powertrain code
		* Chasis code
		* Body code
		* network code

### Lendo a resposta da ECU
* A ECU responde em hexadecimal
* A fórmula para interpretação dos dados varia de acordo com o PID enviado
	* A fórmula pode se repetir para mais de um PID
	* a hipótese atual é de que a fórmula é definida pelos materiais usados no sensor para ler a informação

## Experimento (Um software foi desenvolvido)
### Principais Recursos
* ELM327
* Scala
	* Portabilidade
	* Compatibiidade
	* O funcional ajuda pela passagem de funções por parâmetro facilita na decodificação
	* GUI feita com o default do Scala, uma variação do Swing
* Dois modos de operação
	* Standard
		* Exibe informações de diagnóstico em tempo real
		* O usuário só tem que navegar para a opção que ele deseja visualizar
	* Power Mode
		* O usuário pode enviar comandos para a ECU
 * H2
	* É o banco de dados
	* não precisa de instalação
	* Só pega a informação do PID e do DTC e mostra ao usuário
	* Não utilizou bancos mais tradicionais porque seria exagero
* RxTx
	* Biblioteca em Java para o RS232

### Resultados	
* Comunicação com a ECU - OK!
	* Mercedes Benz E320 V-Engine 1998 and Chevrolet Aveo 2003. 
* Cobertura de comandos - 144/181 (79,55%)
	* não foi tudo por falta de documentação dos modos de operação 05 e 09
* Real Time - Mais ou menos
	* Falta de suporte async ao RS323
		* Problemas de atraso
		* Problemas na exibição de dados (por exemplo x e y de um gráfico)
