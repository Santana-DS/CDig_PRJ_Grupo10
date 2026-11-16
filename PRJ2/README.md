# PRJ2 - Controle discreto com rejeição de perturbações

**[Relatório](https://raw.githubusercontent.com/Santana-DS/CDig_PRJ_Grupo10/main/PRJ2/relatorio/CDig_Relatorio_Grupo10_PRJ2.pdf) · [Vídeo - inserir URL](https://www.youtube.com/)**

## Modelo Simulink modular

A realização discreta foi organizada em seis subsistemas: cenário, ponto de
operação, processo térmico ZOH, controlador PI com anti-windup, observadores e
instrumentação. A separação mantém explícitos o atraso, os estados estimados e
as trajetórias dos sinais.

![Modelo discreto expandido](resultados/figuras/modelo_discreto_expandido.png)

Documentação vetorial: [visão expandida em uma página](simulink/documentacao/modelo_discreto_expandido.pdf) ·
[modelo e subsistemas em sete páginas](simulink/documentacao/modelo_discreto_subsistemas.pdf).

## Resultado em destaque

O ensaio final de uma hora mostra a referência e a saída, a temperatura
ambiente, o PWM do cooler, o comando aplicado e a contribuição do observador
senoidal. O controle escalonado suavizou a resposta sob ventilação e preservou
o seguimento nos regimes nominal e perturbado.

![Ensaio final com perturbações constante e senoidal](resultados/figuras/11_ensaio_final_1h.png)

## Fluxo principal

Adicione `matlab/projeto` ao caminho do MATLAB e execute:

```matlab
ETAPA01_identificar_planta_nominal;
ETAPA02_projetar_controle_continuo(false);
ETAPA03_discretizar_modelos_zoh;
ETAPA04_projetar_controle_discreto(false);
ETAPA05_identificar_planta_com_cooler;
ETAPA06_projetar_controle_escalonado;
```

Os artefatos intermediários são gravados em `resultados/artefatos`. As demais
saídas ficam em subpastas temáticas de `resultados`.

## Índice de evidências e reprodução

O [índice de evidências](resultados/README.md) relaciona diretamente os itens do
projeto ao modelo Simulink, às simulações, aos dados experimentais, ao firmware
e aos scripts que regeneram os resultados do relatório.

`matlab/reproducao` contém:

- validação numérica e no Simulink;
- análise de sensibilidade paramétrica;
- coletores e análises dos ensaios nominal, ventilado e refinado;
- comparação multimodelo e transferência sem tranco;
- geração das figuras finais.

Esses scripts não são etapas adicionais do roteiro: são a trilha de validação
que sustenta as decisões apresentadas no relatório.

## Firmware

- `firmware/final`: implementação definitiva;
- `firmware/historico`: três marcos experimentais preservados para documentar
  a evolução do controlador.

Cada subpasta é um projeto PlatformIO independente e pode ser compilada sem
renomear arquivos.
