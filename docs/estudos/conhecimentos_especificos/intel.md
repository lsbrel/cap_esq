
- https://www.terabyteshop.com.br/glossario/thread-director
- https://maisgeek.com/o-que-sao-p-cores-e-e-cores-em-uma-cpu-intel/
---

**Thread Director**
é um sistema desenvolvido pela intel para gerenciar as ativdades de processamento de um computador. O Thread director fica em tempo real avaliando o estado dos processadores e seus nucleos, avaliando o desemepnho e acompanhando como deve ser feita a melhor distribuição das atividades entre os nucleos de um Processador. Isso importa pois atualmente a Intel possui dois tipos distintos de nucleos, os P-Core e os E-Core. Sendo os P-cores focados na performance, ou seja, no desemepnho de seus processamento e o E-core em eficiencia, sendo ideais para atividades em segundo plano por exemplo.

O thread director é um microcontrolador, ou seja, um hardware, não somente um software. Vale ressaltar que ele é treinado e otimizado com aprendizado de maquina, para realizar a melhor distribuição entre os P-Cores e E-Cores

Vale ressaltar pontos sobre o funcionamento do Thread Director, um deles é que sempre será priorizado os nucleos de performance, de forma que somente quando estes estiverem totalmente preenchido uma reorganização começa acontecer para enviar linhas de processamento para os E-cores.


**Arquitetura Simétrica e Assimétrica**
