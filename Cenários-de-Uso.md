# Monitoramento Contínuo de Planta Industrial

Em uma refinaria de petróleo, existem diversas plantas industriais que funcionam intermitentemente durante o dia e não podem ser paradas, pois isto significa perdas de produção. Estas plantas possuem máquinas pesadas, com possibilidade de sofrerem aquecimentos excessivos e vazamentos de fluídos ao longo de sua operação. Operadores desta planta circulam periodicamente para supervisão. 

O robô é iniciado pelos operadores e percorre rotas pré-definidas durante o dia, incluindo locais que são de difícil acesso para humanos. Seu sensor térmico é capaz de identificar pontos quentes e gerar um mapa de calor da refinaria. O robô identifica manchas de óleo ou água no chão com sua câmera. Ao identificar essas anomalias, o robô envia alertas aos operadores através de sua IHM. Esses alertas podem ser alertas comuns, que significam que o robô identificou algum ponto quente ou manchas/vazamentos ou podem ser alertas de emergência, que significa que o robô não está funcionando como deveria. Ao final do dia, sua interface gera um relatório contendo todas as anomalias e pontos de falha detectados. O operador deve ter acesso ao relatório e com base nos dados e informações captadas pelo robô, identificar e traçar estratégias de comando. 


<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/CasodeUso1.drawio.png" alt="intro" width="800"/>
</p>

# Monitoramento de Centro de Distribuição

Em um centro de distribuição de e-commerce, há uma constante movimentação de operadores e empilhadeiras carregadas de paletes de produtos. A operação das empilhadeiras devem ser supervisionadas, impedindo o bloqueio das rotas das máquinas. Produtos críticos, como inflamáveis, devem ser monitorados constantemente, evitando acidentes. 

Uma frota de robôs móveis pode ser empregada para patrulhar corredores e áreas críticas entre as operações, em horários regulares e fora do horário de funcionamento das empilhadeiras. A câmera do robô, com uma IA embarcada, é capaz de identificar pessoas sem colete refletivo, capacete ou máscara. Além disso, ela é capaz de detectar caixas fora do padrão de empilhamento ou obstáculos no caminho de empilhadeiras. O sensor de temperatura identifica zonas com possível início de foco de incêndio, e emite alertas aos operadores através de sua IHM. Semelhantemente ao caso de uso 1, os alarmes podem ser comuns, que implica na detecção de anomalias por parte do robô, ou podem ser de emergência, para o caso de falha ou problema de funcionamento no robô. Ao final do dia, sua interface gera um relatório contendo todas as anomalias detectadas. O operador deve ter acesso ao relatório gerado pelo robô a fim de traçar estratégias e comandos adaptados aos resultados obtidos.


<p align="center">
<img  src="https://github.com/MateusPincho/RAAI/blob/main/docs/system_model/CasodeUso2.drawio.png" alt="intro" width="800"/>
</p>