# Funcionamento do Robô RAAI

O funcionamento geral do robô RAAI baseia-se em um ciclo contínuo de patrulha inteligente. Os robôs estão espalhados por todo o ambiente industrial, trabalhando em frotas para garantir cobertura integral da planta industrial. Ao receber comandos da estação-base pelo operador da fábrica, o robô, após realizar a verificação de integridade dos componentes, inicia sua missão. 

Durante a patrulha, o robô navega de forma autônoma pelo ambiente, seguindo a rota pré-definida pelo operador. Simultaneamente, ele realiza a coleta contínua de dados de máquinas, como a temperatura de operação, e monitora o estado do ambiente através de sua câmera. Ao detectar anomalias, como objetos fora de lugar, pessoas em Equipamento de Proteção Individual e possíveis defeitos nas máquinas, o robô gera alertas. A cada intervalo programado, os dados e alertas são transmitidos para a estação-base. 

Durante a missão, o robô pode apresentar falhas de funcionamento, ativando rotinas de diagnóstico e tratamento. Uma vez corrigido o problema ou após intervenção do operador, o robô pode retornar à execução normal. Ao final da missão, o robô retorna automaticamente à sua base de carregamento, encerrando o ciclo de funcionamento. O diagrama de estados que ilustra este funcionamento pode ser visualizado na figura abaixo, e a descrição dos estados na tabela em seguida.

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20de%20Estados.drawio.png" alt="estados" />
</p>

| **Estado**                | **Transição**                     | **Próximo Estado**           | **Descrição**                                                                 |
|--------------------------|-----------------------------------|------------------------------|-------------------------------------------------------------------------------|
| Desligado                | Comando de Acionamento            | Inicializando                | Robô é ligado pela central de comando                                         |
| Inicializando            | Inicialização bem sucedida        | Aguardando Missão            | Robô não detecta falhas em componentes e está pronto para iniciar patrulha   |
| Inicializando            | Falha em Inicialização            | Modo de Diagnóstico          | Robô não consegue inicializar componentes e inicia modo de diagnóstico       |
| Modo de Diagnóstico      | Falha Corrigida                   | Aguardando Missão            | Robô detecta e corrige falhas, estando pronto para iniciar patrulha          |
| Aguardando Missão        | Receber Missão                    | Em Movimento                 | Robô recebe comando para iniciar patrulha                                    |
| Em Movimento             | Rota Gerada                       | Realizando Inspeção          | Robô inicia caminhos de patrulha e realiza a coleta de dados da planta       |
| Em Movimento             | Obstáculo Detectado no Caminho    | Desviando de Obstáculos      | Robô detecta obstáculos no caminho e inicia rota alternativa                 |
| Desviando de Obstáculos  | Trajeto Alternativo Encontrado    | Em Movimento                 | Robô desvia de obstáculo em rota alternativa                                 |
| Desviando de Obstáculos  | Desvio Falhou                     | Erro de navegação            | Desvio de objeto falhou e robô parou                                         |
| Erro de navegação        | Replanejamento Local              | Em Movimento                 | Robô inicia replanejamento para voltar à trajeto original                    |
| Realizando Inspeção      | Coleta de Dados                   | Salvando Dados               | Dados coletados pelo robô são salvos localmente                              |
| Salvando Dados           | Salvamento Completo               | Transmitindo Dados           | Dados salvos são enviados para a estação-base                                |
| Transmitindo Dados       | Falha na Transmissão              | Corrigindo Transmissão       | Robô sem conexão com a estação-base                                          |
| Corrigindo Transmissão   | Tentar novamente                  | Transmitindo Dados           | Robô tenta restabelecer conexão com estação-base                             |
| Transmitindo Dados       | Dados transmitidos com sucesso    | Em Movimento                 | Robô envia dados à estação-base e continua a inspeção                        |
| Transmitindo Dados       | Missão Concluída                  | Retornando a Base            | Robô conclui a rota de patrulha e retorna à base de carregamento             |

# Módulos do Sistema

O sistema está dividido em 4 Módulos diferentes, sendo eles: Eletrônica, Planejamento e Navegação, Software e Comunicação. Esses módulos partilham funcionalidades entre si de modo a tornar o sistema integrado, inteligente e o mais sofisticado possível. 

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20Componentes%20-%20RAAI.drawio.png" alt="estados" width=1000/>
</p>

## Eletrônica

Para tornar o robô funcional, é necessário projetar o módulo de controle dos motores. Para movimentar-se, são necessários 4 motores de corrente contínua de 25 Watts de potência e 4 kgf·cm de torque. Rodas omnidirecionais são acopladas nos motores para permitir movimentos em todas as direções. Para acionar os motores, são utilizados o motor driver BTS7960. Sensores NTC são utilizados para monitoramento e gerenciamento térmico dos motores. Encoders de efeito Hall são utilizados para estimar a velocidade das rodas, essencial para os algoritmos de robótica.

Para controlar todos esses módulos e garantir velocidade constante dos motores, o microcontrolador Raspberry Pi Pico RP2040 é utilizado e comunica-se com o módulo de Robótica. Um sistema de baterias será utilizado para fornecer energia aos motores e  ligar todos os módulos de controle dos motores e do robô. O robô contará ainda com um módulo de LEDs gerenciados via GPIO do RP2040 que indica o seu estado operacional (normal, erro, baixa bateria, comunicação perdida).

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20de%20Componentes%20-%20Eletr%C3%B4nica.drawio.png" alt="estados" width=1000/>
</p>

## Planejamento e Navegação

Além de funcional, o robô precisa ser inteligente. O módulo de controle do robô é responsável por realizar a implementação dos algoritmos de navegação autônoma, processar as leituras dos sensores de temperatura e enviá-las para a IHM na central de operações da fábrica. O módulo de robótica conta com um LIDAR 3D, câmeras e sensores de distância, equipamentos necessários para a realização de navegação autônoma segura pelo ambiente. Além disso, o robô conta com um banco de dados local e capacidade de se comunicar com a estação-base.

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20Navega%C3%A7%C3%A3o.drawio.png" alt="estados" width=1000/>
</p>

## Software

A camada de software do robô é de extrema importância, pois ela coordena o fluxo de informações entre os módulos, integrando os sensores e a interface IHM. A Jetson irá operar com o sistema operacional Ubuntu 22.04 LTS, juntamente com o ROS 2 Humble para realizar a integração entre todos os subsistemas do robô. O robô deve processar as imagens capturadas pela câmera e as leituras dos sensores, a fim de detectar se há anomalias pré-determinadas no ambiente. 

As leituras dos sensores, eventos detectados pelo robô, bem como os mapas 3D gerados da fábrica devem ser enviados a uma interface web. Um banco de dados deve armazenar as leituras dos sensores do robô, permitindo consultas futuras. Um serviço de LLM estará disponível aos operadores para consulta e insights sobre os dados capturados pelo robô, bem como para a geração de relatórios personalizados. Estas funcionalidades estarão disponíveis ao operador através de uma GUI na central de operações. 

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20Software.drawio.png" alt="estados" width=1000/>
</p>

## Comunicação

O subsistema de comunicação garante que os dados sejam transmitidos com baixa latência entre o robô, estação de comando e os demais sistemas da fábrica. No próprio robô, os subsistemas de controle se comunicam através do ROS 2.

O servidor, que armazena as informações das missões, recebe os dados de telemetria e envia comandos ao robô através de comunicação via MQTT. Perceba que esta configuração permite que haja vários robôs operando ao mesmo tempo, comunicando-se com o servidor. As informações do servidor são mostradas ao operador através de uma Interface Web, que acessa o banco de dados do servidor através de Websockets. 

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20de%20Comunicacao.drawio.png" alt="estados" width=1000/>
</p>

A figura a seguir apresenta um diagrama de sequência que explicita a comunicação entre os componentes do sistema de maneira mais clara, levando em consideração o processo de solicitação, emissão e confirmação de certificados, bem como o cumprimento do requisito de geração de novos certificados a cada 90 dias.

Além disso, é importante destacar que o objeto “Autentica Certificado” faz parte do Broker MQTT, entretanto, por viés de informação e de forma a tornar o fluxo de sequência o mais exposto possível, optou-se por explicitá-lo de maneira externa ao Broker. 

<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/Diagrama%20de%20Sequ%C3%AAncia.drawio.png" alt="estados" width =1000/>
</p>


