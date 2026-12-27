# Genius by LPA — Desafio de Hardware com Texas Instruments

## 1. Objetivo

Desenvolver uma interface que permita conectar o hardware do Genius a um microcontrolador Texas Instruments estudado na disciplina de Sistemas Digitais.

O desafio consiste em preservar as funções do equipamento, adaptando suas conexões e seus níveis elétricos à nova plataforma.

Esta atividade é independente do desenvolvimento do firmware para Arduino. Você pode concluir primeiro o firmware no hardware original e realizar esta adaptação posteriormente.

Nesta etapa, utilize programas simples para validar as interfaces. A implementação completa do jogo na plataforma Texas Instruments será uma atividade futura.

## 2. Materiais de referência

Utilize:

- O esquemático do Genius V01 R01.
- Os arquivos de montagem e fabricação.
- O datasheet do modelo exato dos sensores TTP223 utilizados.
- O datasheet e o manual de referência do microcontrolador escolhido.
- O esquemático da placa de desenvolvimento Texas Instruments.
- Os datasheets dos componentes acrescentados à interface.

> Não realize a adaptação apenas pela semelhança entre conectores. Confira a função elétrica de cada contato.

## 3. Conheça o hardware original

O projeto utiliza:

- Quatro sensores de toque para os canais do jogo.
- Um sensor de toque para seleção, identificado como SEL.
- Cinco circuitos TTP223.
- Quatro LEDs de indicação na placa.
- Um buzzer identificado como BZ1.
- Um módulo Arduino Nano Super Mini.
- Alimentação de 5 V no circuito apresentado.

Os pads físicos são entradas sensíveis ao toque. A representação colorida dos pads pertence à IHM.

Os quatro LEDs físicos possuem a correspondência:

| Canal | LED no esquemático | Cor |
|---|---|---|
| PAD 1 | D1 | Amarelo |
| PAD 2 | D2 | Azul |
| PAD 3 | D3 | Vermelho |
| PAD 4 | D4 | Verde |

> As referências D1 a D4 dos LEDs não são os números dos pinos digitais do Arduino.

## 4. Identifique a plataforma Texas Instruments

Preencha antes de iniciar:

| Informação | Preenchimento pelo aluno |
|---|---|
| Microcontrolador | |
| Placa de desenvolvimento | |
| Tensão de alimentação | |
| GPIOs disponíveis | |
| Temporizadores disponíveis | |
| Recursos de PWM | |
| Interface de comunicação serial | |
| Ferramenta de programação e depuração | |

Para este desafio, considere uma plataforma com o microcontrolador alimentado em **3,3 Vcc**, respeitando as condições especificadas pelo fabricante.

> Alimentação de 3,3 V não significa tolerância a 5 V nos GPIOs. Essa característica depende do dispositivo, do pino e da configuração utilizada.

Não presuma que todos os microcontroladores Texas Instruments possuem as mesmas características elétricas.

## 5. Faça o mapa de conexões

Identifique a correspondência entre o circuito original e a nova plataforma:

| Sinal | Pino Arduino original | Função | Pino Texas escolhido |
|---|---|---|---|
| `SW_AMARELO` | D3 | Saída do sensor do PAD 1 | |
| `SW_AZUL` | D4 | Saída do sensor do PAD 2 | |
| `SW_VERMELHO` | D5 | Saída do sensor do PAD 3 | |
| `SW_VERDE` | D6 | Saída do sensor do PAD 4 | |
| `SEL` | D11 | Saída do sensor de seleção | |
| LED D1 | D7 | Comando do LED amarelo | |
| LED D2 | D8 | Comando do LED azul | |
| LED D3 | D9 | Comando do LED vermelho | |
| LED D4 | D10 | Comando do LED verde | |
| BZ1 | D12 | Comando do buzzer | |
| Comunicação RX | D0/RX | Recepção serial do Arduino | |
| Comunicação TX | D1/TX | Transmissão serial do Arduino | |
| GND | GND | Referência elétrica | |

As identificações dos pinos Arduino não correspondem automaticamente aos números dos pinos do microcontrolador Texas Instruments.

Considere:

- Disponibilidade dos GPIOs.
- Funções alternativas dos pinos.
- Temporizadores e PWM.
- Interface UART.
- Pinos utilizados pelo depurador.
- Ligações internas da placa de desenvolvimento.

Não comprometa a programação e a depuração sem analisar as consequências.

> O Arduino original deve ser removido ou eletricamente isolado dos sinais assumidos pela nova plataforma. Não conecte duas saídas entre si.

## 6. Planeje a alimentação

No esquema original, os sensores TTP223 são alimentados em 5 V.

O novo microcontrolador trabalhará em 3,3 V. Portanto, será necessário decidir como alimentar cada parte do circuito e como conectar os sinais entre elas.

Registre:

| Parte do circuito | Alimentação original | Alimentação proposta | Justificativa |
|---|---|---|---|
| Microcontrolador | Módulo Arduino | 3,3 V | |
| Sensores TTP223 | 5 V | | |
| LEDs de indicação | Conforme circuito de acionamento | | |
| Buzzer | Conforme circuito de acionamento | | |
| Interface USB/serial | Conforme módulo | | |

Confira:

- Capacidade de corrente das fontes.
- Capacidade dos reguladores.
- Referência comum de GND.
- Desacoplamento dos componentes.
- Condições com apenas uma das placas ligada.
- Possibilidade de alimentação reversa por sinais ou pela USB.

Não una diretamente as saídas de duas fontes ou reguladores sem verificar se essa ligação é permitida.

> A existência de um pino de 5 V na placa de desenvolvimento não significa que seus GPIOs aceitam 5 V.

## 7. Analise os sensores TTP223

### 7.1 Entenda a interface

O pad é conectado à entrada de sensoriamento capacitivo do TTP223.

O microcontrolador recebe a saída digital `Q` do sensor.

Portanto, o firmware Texas Instruments deve ler um sinal digital. Ele não precisa medir diretamente a capacitância do pad.

No esquema, confira os terminais:

- `VDD`: alimentação.
- `VSS`: referência.
- `I`: entrada de sensoriamento.
- `Q`: saída digital.
- `AHLB`: configuração da polaridade.
- `TOG`: configuração do modo de atuação.

As opções e os limites devem ser confirmados no datasheet do componente efetivamente utilizado.

### 7.2 Confira polaridade e modo de atuação

Para cada sensor, determine:

- Nível da saída sem toque.
- Nível da saída durante o toque.
- Comportamento após retirar o dedo.
- Existência de atuação momentânea ou alternada.
- Tempo de estabilização após energização.

O jogo precisa distinguir um novo toque de um toque mantido.

> Não confunda uma configuração alternada do TTP223 com a alternância de estados implementada pelo firmware.

### 7.3 Atenção aos sinais de 5 V

Um sensor alimentado em 5 V pode produzir uma saída incompatível com uma entrada de 3,3 V.

Antes da conexão, compare:

- Nível alto máximo produzido pelo sensor.
- Tensão máxima admitida pelo GPIO.
- Limites de reconhecimento de nível alto e baixo.
- Comportamento do GPIO quando o microcontrolador está desligado.

Não considere somente a tensão medida em uma condição de bancada. A interface deve funcionar dentro dos limites especificados.

### 7.4 Escolha uma estratégia

Avalie duas possibilidades.

#### Estratégia A — Manter os sensores em 5 V

Preserve a alimentação original e projete a adaptação das cinco saídas digitais para o microcontrolador.

A solução pode utilizar, conforme os requisitos:

- Divisores resistivos.
- Buffers.
- Conversores de nível.

Justifique a escolha e verifique carga, corrente, temporização e condições de alimentação.

> Um resistor em série, isoladamente, não garante conversão de 5 V para 3,3 V.

#### Estratégia B — Alimentar os sensores em 3,3 V

Essa alternativa somente deve ser adotada se o datasheet do modelo utilizado permitir.

Verifique:

- Faixa de alimentação.
- Níveis de saída.
- Sensibilidade ao toque.
- Tempo de resposta.
- Desacoplamento.
- Separação elétrica da linha original de 5 V.
- Comportamento dos cinco sensores após a alteração.

Não aplique 3,3 V a uma linha que continue conectada a uma fonte de 5 V.

> A mudança da alimentação deve ser validada em todos os sensores. Não presuma que apenas alterar a fonte encerra a adaptação.

### 7.5 Capacitores de sensibilidade

O esquemático apresenta capacitores opcionais relacionados ao ajuste da sensibilidade dos sensores.

Identifique-os pela conexão e pela referência no documento. Confira a correspondência entre a nota do esquema e os componentes efetivamente desenhados.

Antes de alterar seus valores:

- Consulte o datasheet.
- Observe o comportamento da montagem original.
- Registre o valor instalado.
- Teste acionamentos involuntários e falhas de detecção.

Não altere esses componentes apenas para compensar um problema de nível lógico.

### Teste dos sensores

Para PAD 1 a PAD 4 e SEL:

1. Meça a alimentação.
2. Meça a saída sem toque.
3. Meça a saída durante o toque.
4. Confira a tensão após a adaptação de nível.
5. Teste toque curto e prolongado.
6. Confira a leitura pelo microcontrolador.

Registre:

| Sensor | Sem toque | Com toque | Tensão no GPIO | Resultado |
|---|---|---|---|---|
| PAD 1 | | | | |
| PAD 2 | | | | |
| PAD 3 | | | | |
| PAD 4 | | | | |
| SEL | | | | |

## 8. Adapte os quatro LEDs

O circuito original utiliza um resistor de **390 Ω** em série com cada LED.

Confira no esquema o sentido da corrente e a polaridade de acionamento.

Ao utilizar saídas de 3,3 V, avalie:

- Tensão direta de cada LED.
- Corrente necessária.
- Nível de saída garantido pelo GPIO.
- Corrente máxima por pino.
- Corrente total permitida no dispositivo.

Uma estimativa inicial para acionamento direto é:

```text
R = (tensão disponível − tensão direta do LED) / corrente desejada
```

O cálculo deve considerar as características reais do GPIO e do LED.

LEDs de cores diferentes podem apresentar tensões diretas diferentes. Não suponha o mesmo brilho com o mesmo resistor.

Caso o acionamento direto não seja adequado, projete um estágio com transistor ou outro driver compatível.

### Teste dos LEDs

- Acenda cada LED individualmente.
- Meça ou determine sua corrente.
- Confira o nível lógico de acionamento.
- Teste os quatro LEDs acesos simultaneamente.

> O acionamento simultâneo é necessário na sinalização de derrota e deve respeitar os limites totais de corrente.

## 9. Analise o buzzer BZ1

O esquema apresenta BZ1 conectado ao comando D12 do Arduino.

Identifique o componente instalado e consulte suas características:

- Buzzer ativo ou transdutor passivo.
- Piezoelétrico ou magnético.
- Tensão de operação.
- Corrente exigida.
- Necessidade de proteção ou estágio de acionamento.

O jogo produz frequências diferentes. Portanto, confira se o componente utilizado permite reproduzi-las.

Antes de conectar BZ1 ao GPIO Texas Instruments, verifique se o acionamento direto é permitido.

Se necessário, desenvolva um estágio de interface e documente seus componentes e cálculos.

Proteções devem ser escolhidas conforme a natureza da carga.

> Não substitua BZ1 por um alto-falante diretamente ligado ao GPIO.

### Teste do áudio

Utilize um programa simples para gerar uma frequência conhecida por temporizador ou PWM.

Confira:

- Frequência.
- Amplitude.
- Corrente exigida.
- Funcionamento do estágio de acionamento.

A reprodução completa dos efeitos sonoros não é necessária nesta etapa.

## 10. Analise os LEDs RGB do módulo original

O firmware de referência utiliza três LEDs RGB endereçáveis do módulo Arduino, comandados por D2.

Esses componentes:

- Não são os quatro LEDs do jogo.
- Não são os pads de toque.
- Podem não existir na placa Texas Instruments.

Escolha uma alternativa:

- Acrescentar indicadores externos.
- Utilizar indicadores disponíveis na nova placa.
- Propor uma sinalização equivalente aprovada pelo professor.

Se utilizar LEDs endereçáveis, confira:

- Modelo exato.
- Alimentação.
- Níveis da entrada de dados.
- Temporização.
- Necessidade de conversão de 3,3 V para outro nível.

Não presuma que um sinal de 3,3 V será reconhecido por um dispositivo alimentado em 5 V.

## 11. Planeje a conexão com a IHM

A IHM utiliza uma porta serial disponível no computador.

A nova plataforma precisa oferecer um caminho compatível, como:

- Porta serial virtual fornecida pela placa de desenvolvimento.
- Adaptador USB–UART compatível com os níveis elétricos.
- Implementação USB adequada ao microcontrolador, quando disponível.

Confira no manual da placa se a USB disponível oferece comunicação serial ou apenas programação e depuração.

### UART externa

Quando utilizar um adaptador USB–UART:

- Conecte TX do adaptador ao RX do microcontrolador.
- Conecte RX do adaptador ao TX do microcontrolador.
- Estabeleça GND comum.
- Confira os níveis elétricos nos dois sentidos.
- Analise separadamente a ligação do pino de alimentação.

Não confunda UART em nível lógico com RS-232.

> Não conecte uma interface RS-232 diretamente aos GPIOs.

### Parâmetros de referência

| Parâmetro | Valor |
|---|---|
| Velocidade | 19200 bit/s |
| Bits de dados | 8 |
| Paridade | Nenhuma |
| Bits de parada | 1 |

Nesta etapa, basta validar a transmissão e a recepção de mensagens de teste.

O protocolo completo do jogo está documentado no
[Guia de Firmware](GUIA_FIRMWARE.md).

## 12. Construa a interface

Desenvolva um adaptador, chicote ou placa de interface.

Inclua:

- Identificação dos sinais.
- Indicação de 3,3 V, 5 V e GND.
- Orientação dos conectores.
- Adaptação dos cinco sinais dos sensores.
- Acionamento dos quatro LEDs.
- Interface do buzzer.
- Conexão de comunicação, quando utilizada.
- Pontos acessíveis para medição.

Preserve as funções e a correspondência dos contatos do hardware original.

Se uma ligação original precisar ser modificada, documente a alteração e como restaurá-la.

## 13. Valide por etapas

Não é necessário implementar o jogo completo para validar o hardware.

### Etapa 1 — Inspeção sem alimentação

- Conferir montagem e polaridades.
- Verificar continuidade.
- Procurar curto-circuitos.
- Confirmar isolamento entre saídas.
- Conferir as adaptações de nível.

### Etapa 2 — Alimentação

- Medir as linhas de 3,3 V e 5 V.
- Conferir consumo.
- Verificar ausência de alimentação reversa.

### Etapa 3 — Sensores

- Ler os cinco sensores.
- Registrar níveis com e sem toque.
- Validar sensibilidade e liberação.

### Etapa 4 — LEDs

- Acender individualmente.
- Testar acionamento simultâneo.
- Conferir correntes e brilho.

### Etapa 5 — Áudio

- Gerar uma frequência conhecida.
- Conferir o sinal e o acionamento de BZ1.

### Etapa 6 — Comunicação

- Transmitir e receber mensagens de teste.
- Conferir níveis e parâmetros seriais.

Registre o instrumento, o valor esperado, o valor medido e a conclusão de cada teste.

## 14. Entregáveis

Apresente:

- Identificação da plataforma escolhida.
- Esquemático da interface.
- Mapa completo de conexões.
- Estratégia adotada para os TTP223.
- Lista de componentes.
- Cálculos dos resistores e dos estágios de interface.
- Fotografias da montagem.
- Programas simples de teste.
- Tabela de medições.
- Instruções de alimentação e conexão.
- Limitações e pendências.

## 15. Critérios de avaliação

| Critério | Evidência esperada |
|---|---|
| Compatibilidade elétrica | Limites conferidos e medições registradas |
| Sensores TTP223 | Cinco entradas funcionando corretamente |
| Mapeamento | Correspondência completa dos sinais |
| LEDs | Acionamento individual e simultâneo |
| Áudio | Frequência de teste reproduzida corretamente |
| Comunicação | Transmissão e recepção validadas |
| Documentação | Outra pessoa consegue montar e testar |
| Autonomia | O aluno explica e justifica suas escolhas |

## 16. Checklist final

- [ ] O microcontrolador e a placa estão identificados.
- [ ] A alimentação de 3,3 V foi validada.
- [ ] As linhas de 5 V estão identificadas.
- [ ] A alimentação dos TTP223 está documentada.
- [ ] As cinco saídas dos sensores são compatíveis com os GPIOs.
- [ ] A polaridade e o modo de atuação dos sensores foram verificados.
- [ ] Nenhum pino recebe tensão incompatível.
- [ ] Os limites de corrente são respeitados.
- [ ] Não existe conflito entre saídas.
- [ ] A alimentação reversa foi analisada.
- [ ] Os quatro LEDs funcionam individualmente.
- [ ] Os quatro LEDs podem acender simultaneamente.
- [ ] BZ1 funciona com a interface proposta.
- [ ] A comunicação foi validada, quando incluída.
- [ ] O mapa de conexões está documentado.
- [ ] A montagem funciona após desligar e ligar.

## 17. Próxima etapa: firmware Texas Instruments

Com o hardware validado, implemente o jogo completo na nova plataforma.

Utilize o [Guia de Firmware](GUIA_FIRMWARE.md) como referência funcional e substitua os recursos específicos do Arduino pelos equivalentes disponíveis no microcontrolador escolhido.

Revise especialmente:

- GPIOs.
- Temporizadores.
- Geração de áudio.
- Medição de tempo.
- Armazenamento não volátil da dificuldade.
- Comunicação serial.
- Indicadores luminosos.

O arquivo `.hex` fornecido para Arduino não é compatível com o microcontrolador Texas Instruments.

A gravação deverá utilizar ferramentas e arquivos compilados para a plataforma escolhida.

---

**Proposta didática:** preservar as funções do Genius e demonstrar, por análise e medição, que a nova plataforma está eletricamente compatível com o hardware.

**LPA — Prof. Arnaldo de Matos Gomes**
