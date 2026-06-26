Análise de Desempenho de Redes: Satélite LEO vs. Fibra Óptica

Este repositório contém os dados, scripts e a metodologia aplicados no experimento de avaliação comparativa entre conexões via satélite de órbita baixa (LEO) e links de fibra óptica (curta e longa distância), sob diferentes condições climáticas e cargas de tráfego.

 Introdução e Objetivo do Experimento

O avanço das constelações de satélites de órbita baixa (LEO) trouxe uma alternativa viável para a conectividade em regiões remotas, como áreas isoladas da Amazônia Legal. No entanto, esses sistemas operam em frequências altas (Bandas Ku e Ka) que sofrem atenuação severa diante de eventos climáticos, como a chuva (*Rain Fade*). 

O objetivo deste experimento é analisar empiricamente o impacto da distância, da carga de tráfego e das condições climáticas na **vazão , **latência (RTT)** e **perda de pacotes (retransmissões)** de duas tecnologias de transporte de dados:
1. **Satélite LEO:** Testado em condições de céu limpo e sob forte tempestade.
2. **Fibra Óptica:** Testada em cenários de céu limpo e sob forte tempestade ; curta distância (100 km) e longa distância (1000 km).


 Ferramentas Utilizadas
Para a execução e coleta de dados desta atividade, foram utilizadas duas ferramentas centrais no ecossistema de redes Linux:

**CORE (Common Open Research Emulator):** Emulador de rede baseado em *namespaces* e containers virtuais do Linux, utilizado para desenhar a topologia, conectar os nós (`n1` ao Servidor) e injetar artificialmente os parâmetros físicos de latência e perda de pacotes em cada link.
**iPerf3:** Ferramenta padrão de mercado para testes de largura de banda em redes. Utilizada para injetar rajadas controladas de tráfego TCP  durante janelas estáveis de 30 segundos, gerando os relatórios brutos de performance.

 Como Executar e Capturar os Dados

Após realizar a instalação e configuração do ambiente do emulador **CORE** na sua máquina ou instância:

1.  **Configuração Inicial e Coleta de Vazão:** Siga as instruções do arquivo Tutorial para captura de dados1.txt para aprender a inicializar os nós, rodar o `iperf3` e estruturar as baterias de 30 rodadas automatizadas.
2.  **Análise de Latência e Perda Pura:** Siga as instruções do arquivo Tutorial para captura2.txt para a captura de milissegundos (RTT) e porcentagem de descartes utilizando comandos limpos de `ping` filtrados via Shell Script (Bash).
