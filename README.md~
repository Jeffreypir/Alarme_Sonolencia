<p align="center">
  <img src="figuras/logo_ciencia_jovem.png" alt="Ciência Jovem 2026" height="120">
</p>

<h1 align="center">VISÃO COMPUTACIONAL E ARDUINO</h1>
<h3 align="center">Detecção de sonolência e monitoramento biométrico em tempo real</h3>

<p align="center"><strong>Diário de Bordo — Ciência Jovem 2026</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Ci%C3%AAncia%20Jovem-2026-012BBF?style=flat-square" alt="Ciência Jovem 2026">
  <img src="https://img.shields.io/badge/ODS-3%20Sa%C3%BAde%20e%20bem--estar-2E7D32?style=flat-square" alt="ODS 3">
  <img src="https://img.shields.io/badge/%C3%81rea-Multidisciplinar-3C4A8F?style=flat-square" alt="Área multidisciplinar">
  <img src="https://img.shields.io/badge/status-projeto%20conclu%C3%ADdo-6CDC3C?style=flat-square" alt="Status">
</p>

<p align="center">
  <a href="#sobre">Resumo</a> ·
  <a href="#cronograma">Cronograma</a> ·
  <a href="#junho">Etapas</a> ·
  <a href="#resultados">Resultados</a> ·
  <a href="#equipe">Equipe</a>
</p>

<p align="center">
  <img src="figuras/capa.jpg" alt="Equipe do projeto em frente ao ônibus da empresa parceira" width="100%">
</p>

---

<a name="sobre"></a>

## Sobre o projeto

A sonolência ao volante e as alterações na frequência cardíaca estão entre as principais causas de acidentes graves no transporte rodoviário. Este projeto desenvolveu um sistema embarcado de baixo custo que combina **visão computacional** e **sensor biométrico** para monitorar o operador em tempo real e acionar um alarme antes que o risco se torne um acidente.

A detecção de sonolência usa o método **EAR (Eye Aspect Ratio)**, calculado a partir dos 478 pontos faciais do MediaPipe Face Mesh. Quando o valor médio dos dois olhos permanece abaixo de **0,52 por 15 quadros consecutivos** (cerca de 1,5 s a 10 FPS), o sistema considera que houve fechamento prolongado e não uma piscada. Em paralelo, o sensor **MAX30102** mede frequência cardíaca (BPM) e saturação de oxigênio (SpO₂). A leitura fora da faixa de **50 a 120 BPM** também dispara o alerta.

O Protótipo 3 integra Raspberry Pi 4, Arduino, webcam, display OLED, buzzer e LEDs em um único conjunto autônomo, validado na empresa **J. M. Monteiro da Silva LTDA**, em Arcoverde (PE), no dia **09/11/2026**.

<table>
<tr>
<td align="center"><b>80 h</b><br><sub>formação inicial</sub></td>
<td align="center"><b>10/10</b><br><sub>estudantes concluintes</sub></td>
<td align="center"><b>3</b><br><sub>protótipos funcionais</sub></td>
<td align="center"><b>7</b><br><sub>meses de execução</sub></td>
<td align="center"><b>&lt; 1,5 s</b><br><sub>para detectar o risco</sub></td>
</tr>
</table>

<a name="ficha"></a>

## Ficha de identificação

| Item | Descrição |
|---|---|
| **Título** | Visão computacional e Arduino: detecção de sonolência e monitoramento biométrico em tempo real |
| **Instituição** | Escola de Referência Monsenhor José Kehrle — Arcoverde/PE |
| **Empresa parceira** | J. M. Monteiro da Silva LTDA — Arcoverde/PE |
| **Estudantes** | Thalyta Clara Rodrigues Leite e Clóvis Nerivan Feitosa de Oliveira |
| **Orientação** | Prof. Jefferson Bezerra dos Santos |
| **Área / ODS** | Multidisciplinar / ODS 3 — Saúde e bem-estar |
| **Tema** | Curiosidade que transforma: ciência para resolver problemas |
| **Período** | Junho a dezembro de 2026 |

<a name="sumario"></a>

## Sumário

1. [Sobre o projeto](#sobre)
2. [Cronograma](#cronograma)
3. [Junho e julho — formação dos estudantes](#junho)
4. [Agosto — Protótipo 1: visão computacional](#agosto)
5. [Setembro — Protótipo 2: sensor biométrico](#setembro)
6. [Outubro — Protótipo 3: integração e testes](#outubro)
7. [Novembro — validação com a empresa](#novembro)
8. [Dezembro — consolidação e divulgação](#dezembro)
9. [Resultados](#resultados)
10. [Próximos passos](#proximos)
11. [Estrutura do repositório](#estrutura)
12. [Referências](#referencias)
13. [Equipe](#equipe)

> **Versão em PDF:** [`diario_de_bordo.pdf`](diario_de_bordo.pdf) — documento completo de 25 páginas, com capa e formatação gráfica.

---

<a name="cronograma"></a>

## Cronograma de execução

O cronograma foi organizado em três blocos: formação, desenvolvimento técnico e validação com a empresa.

| Etapa | Jun | Jul | Ago | Set | Out | Nov | Dez |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Formação dos estudantes (80 h) | ● | ● | | | | | |
| Protótipo 1 — visão computacional | | ● | ● | | | | |
| Protótipo 2 — sensor biométrico | | | | ● | | | |
| Protótipo 3 — sistema integrado | | | | | ● | | |
| Testes, calibração e documentação | | | ● | ● | ● | ● | ● |
| Reunião e validação na empresa | | | | | | ● | ● |
| Consolidação e divulgação | | | | | | | ● |

![Distribuição das frentes ao longo dos sete meses de execução](figuras/cronograma.png)

*Figura 1 — Distribuição das frentes ao longo dos sete meses de execução.*

### Entregas

| Entrega | Descrição | Situação |
|---|---|---|
| Formação inicial | Curso de 80 h em lógica, programação, eletrônica e visão computacional. | Concluída |
| Protótipo 1 | Detecção de olhos fechados com webcam, MediaPipe e EAR. | Concluído |
| Protótipo 2 | Leitura de BPM e SpO₂ com o sensor MAX30102. | Concluído |
| Protótipo 3 | Integração em Raspberry Pi 4 e Arduino, com alarme, LEDs e display. | Concluído |
| Validação externa | Demonstração na empresa J. M. Monteiro da Silva LTDA. | Concluída |
| Documentação | Relatório técnico, banner, apresentação, vídeo e este diário. | Concluída |

---

<a name="junho"></a>

## Junho e julho — formação dos estudantes

O primeiro bimestre construiu a base comum da equipe: programação, eletrônica e visão computacional. Foram **80 horas** em quatro módulos, com **10 estudantes** inscritos. As aulas combinavam exposição curta, prática guiada no laboratório e pequenos desafios.

| # | Módulo | Conteúdos e práticas | Evidência |
|:-:|---|---|---|
| 1 | Lógica e Python | Variáveis, condições, repetições, funções e primeiros scripts. | Exercícios e primeiros programas |
| 2 | C/C++ e Arduino | Sketch, portas digitais e analógicas, entrada e saída, serial. | LED piscando, botão e leitura serial |
| 3 | Eletrônica e sensores | Protoboard, resistores, alimentação, I2C, sensores e atuadores. | Circuitos montados em bancada |
| 4 | Visão computacional | Captura de vídeo, OpenCV, MediaPipe e pontos faciais. | Primeira detecção facial |

### Registro das atividades

| Período | Atividade realizada | Produto / registro |
|---|---|---|
| 1ª quinzena de junho | Acolhimento da turma, apresentação do problema da sonolência e diagnóstico inicial. | Problema delimitado |
| 2ª quinzena de junho | Lógica de programação e Python; condição, repetição e funções. | Scripts de treino |
| 1ª quinzena de julho | C/C++ embarcado, Arduino IDE, LED, botão e buzzer. | Sketch de teste e circuito |
| 2ª quinzena de julho | Eletrônica básica, I2C, leitura de sensores, OpenCV e MediaPipe. | Primeira captura e detecção facial |

| Laboratório de informática | Bancada de eletrônica |
|:-:|:-:|
| ![Atividade prática no laboratório](figuras/formacao_1.jpg) | ![Primeiros testes com placa e componentes](figuras/formacao_2.jpg) |
| *Estudantes em atividade prática* | *Primeiros testes com placa e componentes* |

![Estudantes montando circuitos](figuras/formacao_3.jpg)

*Figura 2 — Registros da formação inicial: da lógica de programação à montagem dos primeiros circuitos.*

### Dificuldades e encaminhamentos

- **Abstração da lógica.** Parte da turma teve dificuldade com variáveis, condições e funções. A solução foi usar exemplos curtos, resolver coletivamente e propor desafios graduais.
- **Compra de componentes.** A aquisição de alguns itens eletrônicos atrasou. A equipe reorganizou prioridades e iniciou os testes com o que havia disponível.
- **Montagem dos circuitos.** Erros de ligação e mau contato foram frequentes. O grupo passou a conferir a montagem em duplas e a registrar a pinagem antes de energizar.
- **Primeiro contato com visão computacional.** A instalação das bibliotecas exigiu acompanhamento individual. A equipe produziu um roteiro de instalação e repetiu a prática em pequenos grupos.

> **Lições do bimestre.** A formação precisou ser mais prática do que expositiva. Ao final de julho, os estudantes já montavam circuitos, programavam o Arduino e explicavam o que era um ponto facial.

---

<a name="agosto"></a>

## Agosto — Protótipo 1: visão computacional

A pergunta que orientou o mês foi: *é possível distinguir uma piscada normal de um fechamento prolongado dos olhos usando apenas uma webcam?* O ambiente foi montado com webcam, Python, OpenCV e MediaPipe: captura de vídeo, detecção do rosto, extração dos pontos dos olhos e cálculo do EAR a cada quadro.

### Do rosto ao número

O Face Mesh mapeia o rosto em 478 pontos. Desses, o sistema seleciona seis pontos no contorno de cada olho: dois cantos horizontais e quatro pontos das pálpebras. A distância entre dois pontos é a euclidiana:

$$
d(P_1,P_2)=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
$$

Com as aberturas verticais $`d_1`$ e $`d_2`$ e a largura horizontal $`d_h`$:

$$
\mathrm{EAR}=\frac{d_1+d_2}{2\,d_h}
$$

Para reduzir o efeito de assimetrias e inclinações da cabeça, usa-se a média dos dois olhos:

$$
\mathrm{EAR}_{\text{médio}}=\frac{\mathrm{EAR}_{\text{esquerdo}}+\mathrm{EAR}_{\text{direito}}}{2}
$$

![Pontos de referência do olho](figuras/ear_pontos.png)

*Figura 3 — Pontos de referência do olho: $`d_1`$ e $`d_2`$ são as aberturas verticais; $`d_h`$ é a largura horizontal.*

![Fluxograma do processamento facial](figuras/processamento_facial.png)

*Figura 4 — Processamento facial: captura, extração dos 478 pontos, seleção dos pontos oculares, cálculo do EAR e decisão.*

### Critério de decisão

Uma piscada natural também derruba o EAR por alguns quadros. Para não confundir piscada com sonolência, o sistema passou a exigir persistência:

$$
\mathrm{EAR}_{\text{médio}}(t) < 0{,}52 \quad \text{durante 15 quadros consecutivos}
$$

O limiar de 0,52 foi ajustado empiricamente ao conjunto de pontos e à câmera do projeto. A 10 FPS, 15 quadros equivalem a aproximadamente **1,5 segundo**.

![Critério temporal de decisão](figuras/ear_criterio.png)

*Figura 5 — Critério temporal adotado no Protótipo 1.*

### Registro das atividades

| Período | Atividade | Produto |
|---|---|---|
| 1ª semana | Ambiente Python, OpenCV e MediaPipe; captura de vídeo. | Primeiro vídeo capturado |
| 2ª semana | Extração dos 478 pontos e seleção dos seis pontos de cada olho. | Mapa dos pontos oculares |
| 3ª semana | EAR por olho e EAR médio; registros com olhos abertos e fechados. | Gráficos de EAR em tempo real |
| 4ª semana | Testes de limiar e de número de quadros. | Critério EAR < 0,52 por 15 quadros |

> **Lições de agosto.** A câmera sozinha já identifica o fechamento prolongado. O limiar não pode ser copiado da literatura: precisa ser calibrado para os pontos e a câmera usados. Aprendemos a registrar o EAR junto com o estado do alarme para interpretar os resultados.

---

<a name="setembro"></a>

## Setembro — Protótipo 2: sensor biométrico

O segundo protótipo isolou o **MAX30102**, montado em protoboard e conectado ao Arduino por I2C, com leitura no monitor serial e no display. O sensor usa fotopletismografia (PPG): emite luz vermelha e infravermelha e mede a luz refletida pelo sangue. O sinal tem componente pulsátil (AC) e constante (DC).

![Fluxograma da leitura biométrica](figuras/sensor_biometrico.png)

*Figura 6 — Leitura biométrica: aquisição PPG, cálculo de BPM e SpO₂, envio ao Raspberry Pi e composição do estado do motorista.*

![Sinal PPG nos canais vermelho e infravermelho](figuras/sinal_ppg.png)

*Figura 7 — Sinal PPG com as componentes AC e DC e o intervalo $`\Delta t`$ entre batimentos.*

### Modelo matemático

$$
\mathrm{BPM}=\frac{60}{\Delta t}
\qquad\qquad
R=\frac{AC_{\text{vermelho}}/DC_{\text{vermelho}}}{AC_{\text{infravermelho}}/DC_{\text{infravermelho}}}
\qquad\qquad
\mathrm{SpO_2}=a-bR
$$

Os coeficientes $`a`$ e $`b`$ vêm da calibração do fabricante; a equipe usou a implementação da biblioteca e comparou as leituras com a faixa considerada normal.

### Registro das atividades

| Período | Atividade | Produto |
|---|---|---|
| 1ª semana | Montagem do MAX30102, ligação I2C e leitura dos registros. | Primeiras amostras no serial |
| 2ª semana | Detecção de picos, cálculo de BPM e média móvel. | Leitura estável em repouso |
| 3ª semana | Estimativa de SpO₂ e exibição no display OLED. | BPM e SpO₂ exibidos |
| 4ª semana | Ajuste de pressão do dedo e organização dos dados. | Tabela de testes |

### Dificuldades e soluções

- **Ruído no sinal.** Movimento e pressão do dedo alteravam a leitura. Solução: média móvel e testes com o dedo apoiado e o corpo em repouso.
- **Leituras iniciais instáveis.** O sensor precisa de alguns segundos para estabilizar; esse tempo passou a ser aguardado antes do registro.
- **Integração com o display.** Sensor e display compartilham o barramento I2C, mas têm endereços diferentes (0x57 e 0x3C) e operam juntos.

> **Lições de setembro.** O sensor não entrega um número pronto: entrega um sinal que precisa ser filtrado e interpretado. Posição do dedo e repouso do voluntário mudam o resultado, o que exige um protocolo simples de teste.

---

<a name="outubro"></a>

## Outubro — Protótipo 3: integração e testes

Outubro integrou os dois canais em um sistema embarcado único: Raspberry Pi 4, Arduino, webcam, MAX30102, display OLED, buzzer, LEDs e botão de reinício. O Raspberry Pi cuida da captura de vídeo, do EAR e da decisão; o Arduino cuida do sensor, do alarme, dos LEDs e do display. A comunicação entre os dois é serial, a 9600 baud.

![Arquitetura simplificada do sistema](figuras/arquitetura_veiculo.png)

*Figura 8 — Arquitetura: câmera, processamento, sensor biométrico, Arduino e alarme no contexto do veículo.*

### Parâmetros adotados

| Parâmetro | Valor / definição |
|---|---|
| Limiar do EAR | $`\mathrm{EAR} < 0{,}52`$ |
| Critério temporal | 15 quadros consecutivos abaixo do limiar |
| Taxa de referência | ~10 FPS (equivalente a 1,5 s) |
| Faixa de alerta para BPM | abaixo de 50 ou acima de 120 BPM |
| SpO₂ | medida continuamente e exibida no display |
| Comunicação | serial, 9600 baud |
| Alimentação | Arduino pelo USB do Raspberry Pi; módulos em 3,3 V |
| Display e sensor | I2C — SDA em A4, SCL em A5; 0x3C e 0x57 |
| Botão de reinício | pino D2 com `INPUT_PULLUP` |
| Buzzer e LEDs | D8; LEDs verde, vermelho e azul em D9, D10 e D11 |

![Esquema elétrico do sistema](figuras/esquema_eletrico.png)

*Figura 9 — Esquema elétrico: Arduino Uno, MAX30102, display OLED SSD1306, buzzer, LEDs, botão de reinício e Raspberry Pi 4.*

### Registro das atividades

| Período | Atividade | Produto |
|---|---|---|
| 1ª semana | Montagem do conjunto em bancada e conferência das ligações. | Circuito integrado |
| 2ª semana | Comunicação serial Raspberry Pi ↔ Arduino. | Troca de mensagens estável |
| 3ª semana | Lógica de decisão combinada; testes de piscada e fechamento. | Alarme nos casos previstos |
| 4ª semana | Inicialização automática, botão físico e LEDs de estado. | Sistema autônomo |

### Testes realizados

- distinção entre piscada e fechamento prolongado;
- leitura de BPM e SpO₂ com o sensor em repouso;
- envio e recebimento de dados pela serial;
- acionamento do buzzer e do LED vermelho quando o critério de risco era atendido;
- reinício pelo botão físico e inicialização automática no login;
- estabilidade do conjunto em sessões maiores de uso.

> **Lições de outubro.** Integrar é mais difícil do que montar cada parte. Os problemas apareceram na comunicação entre módulos, na ordem de inicialização e na alimentação. A solução foi testar por blocos e registrar cada mensagem serial.

---

<a name="novembro"></a>

## Novembro — validação com a empresa

Em **09 de novembro de 2026**, a equipe apresentou o equipamento ao proprietário da **J. M. Monteiro da Silva LTDA**, Marcos, e demonstrou a detecção de sonolência, a leitura de BPM e SpO₂ e os alarmes sonoro e visual.

| Apresentação na empresa | Demonstração do sistema |
|:-:|:-:|
| ![Apresentação do equipamento](figuras/validacao_1.jpg) | ![Demonstração com laptop e circuito](figuras/validacao_2.jpg) |
| *Apresentação na mesa de reunião* | *Demonstração do sistema* |
| ![Conversa com o proprietário](figuras/validacao_3.jpg) | ![Detalhes da montagem](figuras/validacao_4.jpg) |
| *Conversa sobre o uso no transporte* | *Detalhes dos componentes* |

*Figura 10 — Demonstração e validação na empresa J. M. Monteiro da Silva LTDA, em 09/11/2026.*

O proprietário validou a viabilidade do sistema e destacou a pulseira com Arduino para medir BPM e SpO₂, com aplicação direta no transporte coletivo e potencial para prevenir acidentes por fadiga.

### Sugestões registradas

| Sugestão da empresa | Encaminhamento para o projeto |
|---|---|
| Comunicação com a sede em tempo real | Estudar transmissão dos dados para a central durante a viagem |
| Registro do tempo até a fadiga | Criar perfil por condutor, com histórico de jornada e pausas |
| Rotas personalizadas | Usar os dados acumulados para ajustar trajetos e pausas |
| Banco de dados de EAR, BPM e SpO₂ | Estruturar o armazenamento com atenção à LGPD (dados de saúde) |
| Pulseira impermeável e confortável | Desenvolver a versão vestível do sensor |
| Instalação por técnico | Prever instalação fixa da câmera e do equipamento no veículo |

> **Lições de novembro.** A validação externa mudou a forma como a equipe enxergava o protótipo. Fixação da câmera e conforto da pulseira passaram a ser requisitos de projeto. O valor do sistema está na combinação entre alerta imediato e dados para gestão da jornada.

---

<a name="dezembro"></a>

## Dezembro — consolidação e divulgação

Dezembro fechou o ciclo: revisão dos registros de EAR, BPM e SpO₂, atualização do relatório técnico, produção do banner, da apresentação e do vídeo, e planejamento das próximas etapas com a empresa.

| Período | Atividade | Produto |
|---|---|---|
| 1ª quinzena | Revisão dos registros e organização dos testes e fotografias. | Base de registros |
| 1ª quinzena | Atualização do relatório técnico e deste diário. | Documentação consolidada |
| 2ª quinzena | Banner, apresentação e roteiro do vídeo. | Material de divulgação |
| 2ª quinzena | Planejamento das próximas etapas e da participação na Ciência Jovem. | Plano de continuidade |

![Equipe na empresa parceira](figuras/equipe_empresa.jpg)

*Figura 11 — Equipe do projeto na empresa parceira, ao final do ciclo de validação.*

### Materiais produzidos

- Relatório técnico final do projeto.
- Banner de apresentação para a Ciência Jovem.
- Apresentação em slides com resultados e demonstração.
- Roteiro e gravação de vídeo de divulgação.
- Este diário de bordo, em Markdown e em PDF.

---

<a name="resultados"></a>

## Resultados

| Indicador | Resultado |
|---|---|
| Formação de estudantes | 10 de 10 concluíram — 100% de conclusão |
| Execução das atividades | Aulas práticas e oficinas dentro do cronograma |
| Desenvolvimento tecnológico | 3 sistemas embarcados montados e testados |
| Resultados técnicos | 3 protótipos funcionais: visão, biometria e sistema integrado |
| Pesquisa e análise de dados | Imagens faciais e sinais de sensor tratados com Python |
| Produção técnica | Relatório, banner, apresentação, vídeo, diário e protótipos |
| Impacto | Formação técnica de jovens e aproximação escola–empresa |

O sistema não substitui o motorista nem elimina o risco: cria uma camada adicional de alerta e de dados para a prevenção. A validação na empresa confirmou que o problema é real e que a solução precisa continuar evoluindo.

---

<a name="proximos"></a>

## Próximos passos

| Frente | Ação prevista | Prioridade |
|---|---|---|
| Monitoramento remoto | Integrar o sistema à sede da empresa para acompanhar o motorista na viagem | Alta |
| Perfil de fadiga | Registrar o tempo de direção até o surgimento dos sinais | Alta |
| Rotas e pausas | Ajustar trajetos e pausas ao perfil de cada condutor | Média |
| Banco de dados e LGPD | Armazenar EAR, BPM e SpO₂ com proteção de dados de saúde | Alta |
| Pulseira vestível | Versão impermeável, confortável e com fixação adequada | Média |
| Novos sensores | Sensor de posição da cabeça e alertas vibratórios | Média |
| Validação ampliada | Testar em veículos reais, com diferentes luzes e posições | Alta |

---

<a name="estrutura"></a>

## Estrutura do repositório

```text
Diario_de_Bordo/
├── README.md                  # este diário de bordo
├── diario_de_bordo.pdf        # versão completa em PDF (25 páginas)
└── figuras/
    ├── capa.jpg
    ├── logo_ciencia_jovem.png
    ├── cronograma.png
    ├── formacao_1.jpg ... formacao_3.jpg
    ├── ear_pontos.png
    ├── ear_criterio.png
    ├── processamento_facial.png
    ├── sensor_biometrico.png
    ├── sinal_ppg.png
    ├── arquitetura_veiculo.png
    ├── esquema_eletrico.png
    ├── validacao_1.jpg ... validacao_4.jpg
    └── equipe_empresa.jpg
```

O PDF incluído neste repositório foi gerado a partir do fonte LaTeX do projeto, mantido fora desta pasta. Para recompilar, na pasta do fonte:

```bash
latexmk -pdf diario_de_bordo.tex
```

---

<a name="referencias"></a>

## Referências

- BLUM, Jeremy. **Explorando o Arduino**: ferramentas e técnicas para engenharia prática. 2. ed. São Paulo: Novatec, 2021.
- BRADSKI, Gary; KAEHLER, Adrian. **Learning OpenCV 3**: computer vision in C++ with the OpenCV library. Sebastopol: O'Reilly Media, 2017.
- MAXIM INTEGRATED. **MAX30102 Datasheet**: high-sensitivity pulse oximeter and heart-rate sensor. Rev. 4, 2016.
- MCKINNEY, Wes. **Python para análise de dados**: tratamento de dados com Pandas, NumPy e IPython. 2. ed. São Paulo: Novatec, 2018.
- MONK, Simon. **Programando com Arduino**: começando com sketches. 2. ed. Porto Alegre: Bookman, 2017.
- OBSERVATÓRIO NACIONAL DE SEGURANÇA VIÁRIA. **Quem somos**. Disponível em: <https://www.onsv.org.br/sobre-nos/institucional>. Acesso em: 2 jun. 2026.
- SOUKUPOVÁ, Tereza; ČECH, Jan. Real-time eye blink detection using facial landmarks. In: **Computer Vision Winter Workshop**, 21., 2016, Rimske Toplice. Ljubljana: Slovenian Pattern Recognition Society, 2016.
- WORLD ECONOMIC FORUM. **The Future of Jobs Report 2025**. Genebra: WEF, 2025.

---

<a name="equipe"></a>

## Equipe

| Integrante | Frente de atuação |
|---|---|
| **Thalyta Clara Rodrigues Leite** | Visão computacional, cálculo do EAR, testes com a câmera e apresentação |
| **Clóvis Nerivan Feitosa de Oliveira** | Eletrônica, MAX30102, integração com Arduino, alarme e testes de bancada |
| **Prof. Jefferson Bezerra dos Santos** | Orientação, oficinas, acompanhamento técnico e articulação com a empresa |

**Escola de Referência Monsenhor José Kehrle** — Arcoverde, Pernambuco

---

<p align="center"><em>Projeto desenvolvido para a Ciência Jovem 2026 — Tema: Curiosidade que transforma: ciência para resolver problemas.</em></p>
