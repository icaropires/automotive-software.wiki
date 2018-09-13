# Automotive Software Architectures - Capitulo 1

## 1.1 SOFTWARE EM CARROS MODERNOS	

* os carros da Tesla são bons exemplos de carros com muitos recursos de software
	* inovações trazidas via software
	* novas e empolgantes features quase todo dia (!?)

* no contexto automotivo, as práticas de desenvolvimento de software requerem mais cuidado
	* design, implementação, verificação e validação
	* devem ser aplicadas de maneira específica


## 1.2 HISTÓRIA DA INDÚSTRIA DE SOFTWARE AUTOMOTIVA

* crescimento contínuo de Software
	* 1970: algoritmos de controle do motor
		* funcionalidades profundamente embarcadas nas funções eletrônicas relacionadas a um domínio único
		* arquiteturas monolíticas e com partes que não se comunicavam
	* 1980
		* telemetria básica (quantidade de combustível, consumo médio de combustível, distância viajada)
		* ABS e caixa de transmissão eletrônicas
	* 1990
		* sistema de navegação (GPS)
		* começo de integração entre componentes eletrônicos
		* mais software em áreas críticas
			* ACC: Adaptative Cruise Control *> controlar a velocidade baseada no carro da frente
			* Esse tipo de coisa introduziu debates importantes com relação a confiança nesses sistemas
	* 2000: sistemas de segurança avançados
		* software começou a dominar inovação na indústria de carros
		* sistemas avançados de suporte ao motorista (facilitar decisões do motorista)
		* padrão AUTOSAR para compartilhar soluções onde possível
			* mudar plataforma de hardware com esforço limitado para adoção do software
			* compartilhamento facilitado de componentes entre fabricantes
			* introdução de um "sistema operacional" comum para os computadores dos carros
	* 2010: conectividade avançada
		* forma completamente nova de projetar eletrônicos em carros
		* carros wireless
		* infraestrutura car*2*car
		* direção autônoma
		* "Many new actors appeared on the market where the car was no longer a final product, but a platform where new functions could be deployed even post*production."

* aumento da necessidade de engenharia de software profissional

* rigoroso processo de engenharia de software leva a:
	* maior qualidade do software
	* complexidade não maior que o necessário
	* garantia de que o software não contribua para fatalidades no trânsito

* arquitetura de Software
	* design de alto nível de abstração de sistemas de software
	* como as funções do software são distribuídas entre os componentes e como os componentes interagem entre sí
	* definida nas fases iniciais do projeto
	* sistematização
		* alocação dos módulos de software em componentes
		* distribuição dos módulos e componentes

## 1.3 TENDÊNCIAS QUE MOLDAM O DESENVOLVIMENTO DE SOFTWARE AUTOMOTIVO

* trabalho de 2007 feito por Pretchner
	* maiores tendências no desenvolvimento de software automotivo
	* é um ditador de tendências desde que foi lançado
	* são 5 as maiores:
		* Heterogeneidade do Software
			* softwares nos carros modernos realizam diferentes funções em diferentes domínios
			* as etapas de engenharia de software tem que se adaptar a isso
		* Distribuição de trabalhos
			* o desenvolvimento de sistemas de software é muitas vezes distribuído entre OEMs e fornecedores
		* Distribuição de software
			* um software automotivo compreende um número de ECUs
			* cada computador possui seu próprio software que precisa cooperar com outras ECUs para completar suas funcionalidades
			* mais dificuldade do desenvolvimento pela complexidade adicionada
		* Variações e Configurações
			* customizações no mesmo carro baseado nos requisitos do país e do usuário
			* tem que ser adaptável
		* Modelos de custo baseado em unidades
			* o preço precisa ser controlado
			* as vezes a OEM precisa otimizar o hardware e o software de forma que a unidade mantenha o preço mas o gasto com o desenvolvimento possa ser aumentado

* algumas novas tendências não listadas no conjunto de Pretchner
	* Conectividade e cooperação
		* carros conectando entre si
		* funcionalidades via internet
		* usar informações da infraestrutura para tomar decisões
	* Funções autônomas
		* direção autônoma

* os carros autônomos precisam de alguns periféricos para compreender suas redondezas

## 1.4 ORGANIZAÇÃO DE SISTEMAS DE SOFTWARE AUTOMOTIVOS

* as OEMs desenvolveram formas diferentes de desenvolvimento

* Práticas comuns entre as OEMs
	* o modelo em V de desenvolvimento 
	* organização dos sistemas elétricos e de software em domínios e subsistemas

* o modelo elétrico é organizado em domínios
	* infotainment e powertrain

* cada domínio tem um conjunto específico de propriedades
	* segurança crítica, orientada ao usuário, realtime, etc

* cada domínio possui subsistemas

* cada subsistema possui um conjunto específico de funções (algumas OEMs chamam de sistemas)
	* segurança ativa, suporte avançado ao motorista, etc

* esses subsistemas agrupam um número de elementos lógicos e realizam uma funcionalidade

* essas funcionalidades muitas vezes são agrupadas em funções
	* as funções as vezes são chamadas funções fim*a*fim
	* Adaptative Cruise Control, navegação, etc

* cada subsistema contém um número de componentes

* esses componentes incluem partes menores de elementos de software que realizam parte da funcionalidade

* esses componentes são organizados em módulos de software 
	* são arquivos de código fonte com um conjunto de classes, métodos, etc
	* essas classes, métodos, etc. são referenciadas como componentes lógicos de software

* o termo "arquitetura de software" pode ser usado em quase todos os níveis dessa arquitetura, menos no mais baixo
	* arquitetura do sistema elétrico
		* organização do hardware e software quase que no carro todo
	* arquitetura das ECUs
		* organização lógica dos subsistemas de software, componentes e módulos da ECU
	* dependendo do tamanho da ECU, ela poderia ter componentes e módulos internos

## 1.5 ARQUITETANDO COMO UMA DISCIPLINA

### Arquiteto
* define os estilos arquiteturais gerais
* define os princípios que guiarão o desenvolvimento do sistema
* garantir que os princípios definidos serão seguidos durante todo o ciclo de vida do sistema de software
* arquitetar é o correspondente técnico do gerente do projeto
* como criar objetos, enviar mensagens, implantar componentes nas ECUs
* balancear requisitos de qualidadeo
* confirmam se uma funcionalidade pode ser realizada pelo sistema elétrico considerando cabos, número de ECUs, etc
* "como habilitar feeds de vídeo pela rede sem adicionar novos cabos?"
* "Quantas ECUs?"
* "Qual protocolo de comunicação utilizar entre as ECUs"
* alto nível de abstração
* comprensão holística do sistema
* parte central do time de software
* entendem o porque das coisas estarem acontecendo ao invés de só fazer as coisas
* função orientada a documentação, porque as decisões e etc. precisam ser comunicadas, consistentes e reforçadas
* se fala sobre análises e avaliações

### Designers
* tomarão decisões dentro das fronteiras e princípios estabelecidos pelo arquiteto
* absorver bem os princípios e decisões tomadas pelo arquiteto e transformá*las em código ou modelos executáveis
* implementar a estrutura definida em alto nível em estruturas de baixo nível
	* componentes usando classes e blocos
	* ECUs executando processos
* requer conhecimento especializado e competência num domínio em particular
* focado nas entidades do software e sua interação com o hardware específico
* focado no código e modelos executáveis ao invés de análises abstratas e modelagem
* primeiro lugar onde se discute testes e execução

### Gerente do projeto
* monitorar o escopo, cronograma e custo
* "ágil ou cachoeira?"
* negociar contratos
* medir progresso do projeto
* garantir que uma funcionalidade pode ser realizada dentro do orçamento
* balancear custos e recursos e cronograma
* gerenciar o projeto e não o produto
