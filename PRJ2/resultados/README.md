# Evidências e reprodução do PRJ2

Este índice complementa o relatório de seis páginas e permite localizar e
reproduzir cada resultado sem substituir a argumentação apresentada nele.

## Correspondência com os critérios do projeto

| Item | Evidência | Dados e reprodução |
|---|---|---|
| Modelo discreto em z | [modelo Simulink final](../simulink/Prj2CDig_discreto_PRJ2.slx), [vista expandida](../simulink/documentacao/modelo_discreto_expandido.pdf) e [seis subsistemas](../simulink/documentacao/modelo_discreto_subsistemas.pdf) | [discretização ZOH](../matlab/projeto/ETAPA03_discretizar_modelos_zoh.m) |
| Projeto em espaço de estados | controlador PI com canal integral e observadores térmico e senoidal no modelo final | [projeto discreto](../matlab/projeto/ETAPA04_projetar_controle_discreto.m) |
| Polos, saturação e tempo de subida | ganhos, polos do controlador e observador, atraso explícito e saturação PWM16 | [validação numérica](../matlab/reproducao/ETAPA05_validar_controle_discreto.m) |
| Simulação do observador de perturbações | casos desligado, ligado e comparação quantitativa abaixo | [validação no Simulink](../matlab/reproducao/ETAPA05B_validar_modelo_discreto_simulink.m) |
| Resposta experimental na ESP32 | ensaio integral de uma hora com referência, saída, ambiente, cooler, controle e perturbação estimada | [CSV bruto](../dados/ensaio_controle_refinado.csv) e [plotagem final](../matlab/reproducao/ETAPA08_plotar_resultados_finais.m) |
| Implementação | [firmware definitivo](../firmware/final/src/main.cpp) | [projeto PlatformIO](../firmware/final/platformio.ini) |

## Modelo Simulink e subsistemas

O arquivo [`Prj2CDig_discreto_PRJ2.slx`](../simulink/Prj2CDig_discreto_PRJ2.slx)
é a fonte de verdade da realização discreta. A arquitetura separa cenário,
ponto de operação, processo térmico ZOH, controlador PI com anti-windup,
observadores e instrumentação.

![Modelo discreto expandido](figuras/modelo_discreto_expandido.png)

- [visão expandida em uma página](../simulink/documentacao/modelo_discreto_expandido.pdf);
- [modelo e subsistemas em sete páginas](../simulink/documentacao/modelo_discreto_subsistemas.pdf);
- [modelo contínuo de referência](../simulink/Prj2CDig_continuo_professor.slx).

## Simulações completas

Os três painéis usam o mesmo cenário de uma hora e distinguem a atuação do
observador senoidal da resposta do PI com anti-windup.

### Observador desligado

![Simulação com observador desligado](figuras/02_sim_observador_desligado.png)

### Observador ligado

![Simulação com observador ligado](figuras/03_sim_observador_ligado.png)

### Comparação quantitativa

![Comparação do erro e da compensação](figuras/04_sim_comparacao_observador.png)

As métricas correspondentes estão em
[`metricas_observador.csv`](metricas/metricas_observador.csv).

## Ensaio experimental integral

A figura abaixo preserva em um único painel os sinais solicitados: referência
`R`, saída `Y`, temperatura ambiente `Ta`, perturbação do cooler `W`, controle
aplicado `Us` e contribuição ativa do observador `e_sin`.

![Ensaio final de uma hora](figuras/11_ensaio_final_1h.png)

- [seguimento R/Y em coluna dupla](figuras/12_ensaio_final_RY_coluna_dupla.png);
- [controle aplicado e perturbação estimada](figuras/14_ensaio_final_Us_esin.png);
- [dados brutos do ensaio final](../dados/ensaio_controle_refinado.csv);
- [histórico dos três marcos experimentais](../firmware/historico/).

Nenhum dos arquivos brutos é alterado pelos scripts de reprodução. Figuras e
métricas são produtos derivados e podem ser regenerados a partir dos CSVs.
