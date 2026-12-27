# Genius by LPA — Guia para desenvolver o firmware

## 1. O desafio

Desenvolva seu próprio firmware para o Genius utilizando o Arduino e o hardware original do projeto.

O equipamento deve:

- Sortear uma sequência de acionamentos.
- Apresentar a sequência com LEDs e sons.
- Receber a resposta pelos quatro sensores de toque.
- Comparar cada resposta com o elemento esperado.
- Aumentar o tamanho da sequência após uma rodada correta.
- Identificar resposta incorreta, tempo esgotado e vitória.
- Permitir selecionar e armazenar a dificuldade.
- Funcionar independentemente da IHM.
- Comunicar os eventos do jogo à IHM.

Utilize a [Central de Firmware LPA](https://armgomes.github.io/LPA/) para observar o funcionamento de referência.

Este guia apresenta requisitos e pistas. A organização e a implementação do programa fazem parte do desafio.

## 2. Conheça o hardware

O projeto possui quatro pads de toque para jogar e um sensor de seleção, identificado como SEL.

Os pads físicos são entradas sensíveis ao toque. Sua representação colorida pertence à IHM. Na placa física, existem quatro LEDs associados aos quatro canais.

### Entradas e saídas

| Canal | Entrada do sensor | Saída do LED | Identificação na IHM |
|---|---|---|---|
| PAD 1 | D3 | D7 — LED D1 | Amarelo |
| PAD 2 | D4 | D8 — LED D2 | Azul |
| PAD 3 | D5 | D9 — LED D3 | Vermelho |
| PAD 4 | D6 | D10 — LED D4 | Verde |
| SEL | D11 | — | Seleção de dificuldade |
| Áudio | — | D12 | Som |
| Serial | D0/RX e D1/TX | Interface USB da placa | Comunicação |

> As referências LED D1 a LED D4 do esquemático não correspondem aos números dos pinos digitais do Arduino.

Os sensores utilizam circuitos TTP223. O firmware lê suas saídas digitais; não precisa implementar a medição capacitiva.

Confira no esquemático e no datasheet a polaridade e o modo de funcionamento dos sensores.

O firmware de referência trata os quatro canais de jogo como ativos em nível alto. Confirme esse comportamento na montagem e teste SEL separadamente.

Configure explicitamente todas as entradas e saídas.

> Não ative resistores internos de pull-up apenas por hábito. A configuração das entradas deve respeitar as características elétricas das saídas dos sensores.

### Teste da etapa

Leia cada sensor e acenda somente o LED correspondente. Registre os níveis lógicos com e sem toque.

## 3. Organize o programa em estados

Uma organização possível é:

- Inicialização.
- Configuração da dificuldade.
- Preparação da partida.
- Apresentação da sequência.
- Recepção da resposta.
- Intervalo entre rodadas.
- Derrota.
- Vitória.

Separe as responsabilidades em funções.

Mantenha distintas as informações:

| Informação | Significado |
|---|---|
| Sequência sorteada | Elementos que deverão ser apresentados |
| Tamanho da rodada | Quantidade de elementos exigidos nessa rodada |
| Posição de apresentação | Elemento que a máquina está apresentando |
| Posição de resposta | Elemento que o jogador deve informar |
| Limite da dificuldade | Maior tamanho de rodada da partida |

> Dica: uma partida contém várias rodadas. Não reinicialize toda a partida ao concluir uma rodada.

## 4. Gere a sequência

Represente os quatro canais pelos valores de 1 a 4.

Sorteie a sequência uma vez por partida e armazene-a em um vetor com capacidade suficiente para o maior nível.

Na primeira rodada, apresente apenas o primeiro elemento. Na segunda, apresente os dois primeiros. Continue dessa forma até o limite da dificuldade.

Não sorteie novamente os elementos já apresentados a cada rodada.

A referência utiliza `random(1, 5)`: o limite superior não participa do sorteio.

Uma leitura de A0 é utilizada como semente na referência. Isso pode variar as partidas, mas não garante sequências sempre diferentes.

### Teste da etapa

Observe várias rodadas. Cada rodada deve preservar o início da anterior e acrescentar um elemento.

## 5. Apresente LEDs e sons

Associe cada canal ao seu LED e som:

| Canal | Constante de frequência da referência |
|---|---|
| PAD 1 | `NOTE_CS3` |
| PAD 2 | `NOTE_E4` |
| PAD 3 | `NOTE_A3` |
| PAD 4 | `NOTE_E3` |

Utilize `tone()` para gerar o som e sincronize a indicação luminosa com sua duração.

Na referência, a duração muda conforme a posição do elemento dentro da sequência:

| Posição, contando a partir de 1 | Duração |
|---|---|
| 1 a 6 | 420 ms |
| 7 a 14 | 320 ms |
| 15 em diante | 220 ms |

O silêncio entre elementos apresentados é de **100 ms**.

A pausa inicial entre rodadas é de **1500 ms**.

> Dica: calcule a duração a partir da posição. Evite depender de um valor que tenha sobrado de outra etapa do programa.

### Teste da etapa

Confira se dois elementos iguais consecutivos são percebidos como dois acionamentos distintos.

## 6. Receba a resposta do jogador

Após apresentar a rodada:

1. Aguarde um novo acionamento.
2. Identifique o canal.
3. Acione seu LED e som.
4. Compare com o elemento esperado.
5. Aguarde a liberação antes de aceitar outro acionamento.
6. Avance somente se a resposta estiver correta.

O tempo máximo de espera da referência é de **5 segundos para cada próximo acionamento**, e não para a rodada inteira.

Use a diferença entre valores de `millis()` para medir esse intervalo.

Defina como tratar dois sensores acionados simultaneamente e documente a escolha.

### Teste da etapa

Verifique:

- Resposta correta.
- Canal errado.
- Ausência de resposta.
- Toque mantido.
- Dois sensores acionados simultaneamente.

## 7. Implemente as dificuldades

| Nível | Identificação | Maior sequência | Total de respostas em rodadas concluídas |
|---|---|---|---|
| 1 | Fácil | 8 | 36 |
| 2 | Médio | 14 | 105 |
| 3 | Intermediário | 20 | 210 |
| 4 | Difícil | 31 | 496 |

O total acumulado corresponde a:

```text
T = N × (N + 1) / 2
```

Nesse cálculo, `N` é o tamanho da última rodada concluída.

Não confunda a quantidade de elementos da última rodada com a soma dos elementos de todas as rodadas.

O total da tabela considera somente as respostas do jogador, sem incluir a apresentação feita pela máquina.

> Se houver erro no meio de uma rodada, diferencie os acionamentos realizados nessa tentativa das respostas pertencentes a rodadas integralmente concluídas.

## 8. Selecione e armazene a dificuldade

Implemente uma etapa de configuração na inicialização:

- SEL permite percorrer os quatro níveis.
- Um toque em qualquer pad confirma a escolha.
- Os quatro LEDs da placa sinalizam o modo de configuração.
- O nível confirmado é armazenado na EEPROM.
- Na próxima inicialização, o valor é recuperado.

Valide o conteúdo lido da EEPROM. Se estiver fora de 1 a 4, utilize Fácil.

Utilize `EEPROM.update()` para evitar gravações desnecessárias.

> A condição de entrada na configuração deve respeitar a polaridade real de SEL. Não copie uma condição lógica sem verificar o sinal no hardware.

Evite várias mudanças de nível causadas por um único toque prolongado.

### Indicadores RGB do módulo

A referência utiliza também três LEDs RGB endereçáveis presentes no módulo Arduino, comandados por D2.

Eles são diferentes dos quatro LEDs do jogo.

| Dificuldade | Indicação no módulo |
|---|---|
| Fácil | LED físico 1 verde |
| Médio | LED físico 2 verde |
| Intermediário | LED físico 3 verde |
| Difícil | Os três LEDs verdes |

A referência utiliza:

- Biblioteca Adafruit NeoPixel.
- Três LEDs.
- Configuração `NEO_GRB + NEO_KHZ800`.
- Brilho global igual a 2.

No código de referência:

| Índice da biblioteca | LED físico |
|---|---|
| 0 | LED 3 |
| 1 | LED 2 |
| 2 | LED 1 |

Confira se o módulo utilizado possui esses indicadores. A ausência deles não deve impedir o funcionamento básico do jogo.

### Teste da etapa

Selecione um nível, desligue e ligue o equipamento e confira sua recuperação.

## 9. Trate derrota e vitória

### Derrota

Considere derrota quando houver:

- Acionamento diferente do esperado.
- Tempo esgotado para a próxima resposta.

Na referência, os quatro LEDs acendem durante o efeito sonoro de encerramento e apagam ao terminar.

### Vitória

Considere vitória somente quando a última rodada do nível for integralmente respondida corretamente.

### Arquivos fornecidos

Na pasta **06 - Firmware** do ZIP, utilize:

- `Game_Over.h`.
- `Vitoria.h`.

Confira os nomes dos vetores, seus tipos e suas dependências antes de incluí-los.

O programa também utiliza constantes de frequência de `pitches.h`. Verifique se esse arquivo está disponível.

Utilize os dados musicais fornecidos e preserve os créditos e as condições de uso dos arquivos.

### Reprodução dos efeitos

Organize uma função que receba:

- O vetor de notas.
- O vetor de durações.
- A quantidade de elementos.

A referência calcula:

```text
duração em milissegundos = 1000 / valor absoluto do elemento de duração
```

Quando o valor é negativo, a duração aumenta em 50%.

O intervalo entre os inícios das notas corresponde a aproximadamente 1,30 vez a duração calculada.

Trate pausas sem emitir som, evite divisão por zero e confira se os vetores possuem a mesma quantidade de elementos.

### Encerramento e nova partida

Defina e documente como iniciar outra partida.

O firmware fornecido possui esperas bloqueantes em alguns caminhos de derrota e vitória. Não é necessário reproduzir esses bloqueios na sua solução.

O jogo individual deve permanecer utilizável sem depender de um comando da IHM.

## 10. Comunicação entre o firmware e a IHM

A IHM apresenta visualmente o que acontece no equipamento. Para isso, o firmware transmite mensagens durante os eventos do jogo.

A comunicação ocorre em dois sentidos:

- **Firmware → IHM:** informa acontecimentos do jogo.
- **IHM → firmware:** solicita uma configuração.

Implemente primeiro o jogo independente e depois acrescente a comunicação.

### 10.1 Configuração da comunicação

Inicialize a comunicação serial em `setup()`:

```cpp
Serial.begin(19200);
```

Configure a IHM ou o Monitor Serial com:

| Parâmetro | Configuração |
|---|---|
| Velocidade | 19200 bit/s |
| Bits de dados | 8 |
| Paridade | Nenhuma |
| Bits de parada | 1 |

As mensagens enviadas pelo firmware utilizam `Serial.println()`: cada chamada termina uma linha com CRLF.

Preserve os textos, os espaços, as letras maiúsculas e os acentos apresentados neste guia. A codificação dos textos deve ser compatível com a IHM.

> A IHM deve processar linhas completas. Uma leitura da porta serial pode trazer somente parte de uma mensagem ou várias mensagens juntas.

### 10.2 Evento: inicialização da partida

Após configurar as entradas, as saídas e a comunicação, informe:

```cpp
Serial.println("Partida inicializada");
```

**Quando enviar:** na inicialização de uma partida.

**O que significa:** o firmware iniciou uma nova partida e a IHM deve preparar sua apresentação para acompanhá-la.

Essa mensagem não significa necessariamente que o primeiro elemento será apresentado imediatamente. Ainda pode ocorrer a seleção da dificuldade.

Na versão fornecida, a mensagem aparece em `setup()` e também em um caminho de preparação de nova partida.

Não a envie no início de cada rodada: uma partida pode conter várias rodadas.

### 10.3 Evento: informação da dificuldade

Depois de recuperar ou selecionar o nível, envie:

```cpp
Serial.println("Nível de dificuldade selecionado");
Serial.println(nivelDificuldade);
```

São **duas linhas consecutivas**.

Por exemplo, para o nível Médio:

```text
Nível de dificuldade selecionado
2
```

**Primeira linha:** avisa que a próxima linha contém o nível.

**Segunda linha:** informa um número inteiro de 1 a 4.

| Valor | Dificuldade | Maior sequência |
|---|---|---|
| 1 | Fácil | 8 elementos |
| 2 | Médio | 14 elementos |
| 3 | Intermediário | 20 elementos |
| 4 | Difícil | 31 elementos |

**Comportamento esperado da IHM:** ao receber a primeira linha, aguardar a seguinte e interpretá-la como nível.

> Não envie mensagens de diagnóstico entre essas duas linhas.

O firmware de referência também transmite esse par de mensagens durante as mudanças de nível na configuração.

### 10.4 Evento: entrada na seleção de dificuldade

Quando entrar no estado de configuração, envie:

```cpp
Serial.println("SEL On");
```

**Quando enviar:** uma vez, na entrada desse estado.

**O que significa:** o equipamento está selecionando a dificuldade, e não recebendo respostas de uma rodada.

**Comportamento esperado da IHM:** indicar que a configuração está em andamento.

`SEL On` representa o estado de configuração. Não precisa ser enviado a cada leitura de SEL.

### 10.5 Evento: mudança de nível na configuração

A cada mudança aceita de nível, atualize os indicadores do hardware e informe o valor:

```cpp
Serial.println("Nível de dificuldade selecionado");
Serial.println(nivelDificuldade);
```

**Comportamento esperado da IHM:** atualizar a indicação do nível apresentado ao usuário.

Uma pressão prolongada em SEL não deve provocar várias mudanças involuntárias.

### 10.6 Evento: confirmação da dificuldade

Quando um dos quatro pads confirmar a escolha:

1. Armazene o nível na EEPROM.
2. Encerre o estado de configuração.
3. Informe:

```cpp
Serial.println("SEL Off");
```

4. Finalize a sinalização de configuração no hardware.

**O que significa:** a seleção foi encerrada.

Na versão fornecida, após o retorno da função de seleção, o nível é informado novamente:

```cpp
Serial.println("Nível de dificuldade selecionado");
Serial.println(nivelDificuldade);
```

A IHM deve aceitar essa confirmação sem interpretá-la como uma nova partida.

### 10.7 Evento: apresentação de um elemento pela máquina

Durante a apresentação da sequência, cada canal possui uma mensagem de início e outra de fim.

| Canal | Cor na IHM | Início | Fim |
|---|---|---|---|
| PAD 1 | Amarelo | `1 On` | `1 Off` |
| PAD 2 | Azul | `2 On` | `2 Off` |
| PAD 3 | Vermelho | `3 On` | `3 Off` |
| PAD 4 | Verde | `4 On` | `4 Off` |

Exemplo para o PAD 2:

Ao iniciar a indicação sonora e luminosa:

```cpp
Serial.println("2 On");
```

Ao terminar a indicação e apagar seu LED:

```cpp
Serial.println("2 Off");
```

**Comportamento esperado da IHM:**

- `2 On`: ativar visualmente o PAD 2.
- `2 Off`: desativar essa indicação.

A mensagem acompanha a indicação no hardware. Ela não substitui os comandos que acionam o LED e o som.

> Mesmo que dois elementos consecutivos sejam iguais, envie o fim do primeiro e o início do segundo.

Exemplo:

```text
2 On
2 Off
2 On
2 Off
```

### 10.8 Evento: resposta do jogador

Os acionamentos do jogador utilizam o sufixo `R`.

| Canal | Início da resposta | Fim da indicação |
|---|---|---|
| PAD 1 | `1 On R` | `1 Off R` |
| PAD 2 | `2 On R` | `2 Off R` |
| PAD 3 | `3 On R` | `3 Off R` |
| PAD 4 | `4 On R` | `4 Off R` |

Exemplo: o jogador aciona o PAD 3.

Ao aceitar o acionamento e iniciar sua indicação:

```cpp
Serial.println("3 On R");
```

Ao encerrar a indicação:

```cpp
Serial.println("3 Off R");
```

**Comportamento esperado da IHM:** apresentar esse evento como resposta do jogador, diferenciando-o da apresentação feita pela máquina.

Envie o canal efetivamente acionado, mesmo quando a resposta estiver errada.

> O sufixo `R` significa resposta. Ele não informa que houve acerto.

No firmware fornecido, `Off R` é enviado ao terminar a indicação temporizada, antes da espera pela liberação do sensor. Portanto, não representa necessariamente o instante em que o dedo saiu do pad.

### 10.9 Evento: derrota por resposta incorreta

Se o jogador acionar o canal errado:

1. Apresente o acionamento realizado.
2. Finalize sua indicação com `Off R`.
3. Acenda os quatro LEDs para sinalizar derrota.
4. Envie:

```cpp
Serial.println("G On");
```

5. Reproduza o efeito sonoro de encerramento.
6. Apague os quatro LEDs.
7. Envie:

```cpp
Serial.println("G Off");
```

**`G On`:** início da sinalização de Game Over.

**`G Off`:** término dessa sinalização.

`G Off` não significa que uma nova partida começou. Uma nova partida exige sua própria preparação e mensagem de inicialização.

Exemplo: o jogador errou ao acionar o PAD 1:

```text
1 On R
1 Off R
G On
G Off
```

> Preserve essa ordem. A IHM precisa receber o fim da resposta antes do início da derrota.

### 10.10 Evento: derrota por tempo esgotado

Se nenhum novo acionamento for aceito dentro do limite de 5 segundos, inicie a sinalização de derrota:

```cpp
Serial.println("G On");
```

Após o efeito sonoro e o desligamento dos LEDs:

```cpp
Serial.println("G Off");
```

Não envie `On R` ou `Off R` se não houve acionamento.

Exemplo:

```text
G On
G Off
```

O protocolo atual não informa explicitamente se a derrota ocorreu por erro ou por tempo esgotado.

### 10.11 Evento: rodada concluída corretamente

Na versão fornecida, não existe uma mensagem específica de “rodada concluída”.

O firmware controla internamente:

- A posição esperada da resposta.
- A conclusão da rodada.
- O aumento da sequência.
- O intervalo até a próxima apresentação.

Não invente uma mensagem esperando que a IHM existente já saiba interpretá-la.

Se quiser acrescentar esse evento, documente a extensão e adapte também a IHM.

### 10.12 Evento: vitória

A versão fornecida reproduz o efeito de vitória, mas não transmite uma mensagem serial específica para esse evento.

A integração deve considerar essa limitação.

Uma mensagem futura de vitória deve ser definida em conjunto com a IHM.

Não utilize `G On` e `G Off` para indicar vitória: essas mensagens representam derrota.

### 10.13 Exemplo de uma rodada correta

Considere uma rodada de dois elementos: PAD 2 e PAD 4.

O firmware apresenta:

```text
2 On
2 Off
4 On
4 Off
```

Depois, o jogador responde:

```text
2 On R
2 Off R
4 On R
4 Off R
```

O firmware compara as respostas e prepara a próxima rodada.

As mensagens distinguem apresentação e resposta, mas não contêm um marcador explícito separando essas fases.

### 10.14 Comando recebido: configuração de jogadores

A IHM pode enviar a letra `A` seguida de um número de 2 a 8:

| Comando recebido | Solicitação |
|---|---|
| `A2` | Disputa alternada com 2 jogadores |
| `A3` | Disputa alternada com 3 jogadores |
| `A4` | Disputa alternada com 4 jogadores |
| `A5` | Disputa alternada com 5 jogadores |
| `A6` | Disputa alternada com 6 jogadores |
| `A7` | Disputa alternada com 7 jogadores |
| `A8` | Disputa alternada com 8 jogadores |

Por exemplo, para quatro jogadores, a IHM transmite:

```text
A4
```

Os caracteres são recebidos pelo firmware com recursos como `Serial.available()` e `Serial.read()`.

> O comando vem da IHM. Não utilize `Serial.println("A4")` para recebê-lo: isso enviaria o texto no sentido contrário.

O receptor deve:

1. Identificar a letra `A`.
2. Receber o próximo caractere.
3. Validar se representa um número de 2 a 8.
4. Registrar a quantidade solicitada.
5. Aplicar a configuração em um momento permitido pelo jogo.

A versão fornecida não exige quebra de linha para o comando.

Se houver CR ou LF após o comando, descarte-os de maneira controlada, sem comprometer a leitura do próximo comando.

### 10.15 Receber não significa aplicar imediatamente

Diferencie:

- O momento em que os bytes chegam.
- O momento em que o firmware os processa.
- O momento em que a configuração entra em vigor.

**Na versão fornecida, a função que interpreta `A2` a `A8` é consultada após uma derrota na modalidade sequencial.**

Portanto, esse código não aplica a configuração continuamente durante todas as etapas da partida.

Uma implementação melhor pode receber comandos durante o jogo e manter uma configuração pendente, aplicando-a somente entre partidas.

Documente a regra escolhida e mantenha a IHM coerente com ela.

> Não reinicie uma rodada no meio de uma resposta apenas porque chegou um comando de configuração.

### 10.16 Recepção sem bloqueios

Os caracteres de um comando podem chegar em momentos diferentes:

```text
Primeiro chega: A
Depois chega:   4
```

O firmware não deve travar esperando o segundo caractere.

Utilize um pequeno estado de recepção e valide os caracteres. Considere um tempo limite para descartar comandos incompletos.

Teste:

- Comando completo.
- Caracteres recebidos separadamente.
- Vários comandos consecutivos.
- Comando fora da faixa, como `A9`.
- Caracteres desconhecidos.
- Quebras de linha entre comandos.

### 10.17 Limites dos comandos existentes

No firmware fornecido, não estão definidos comandos para:

- Iniciar ou reiniciar uma partida.
- Alterar diretamente a dificuldade.
- Pausar ou continuar o jogo.
- Selecionar individualmente o jogador ativo.
- Retornar à modalidade sequencial.

Também não existe uma mensagem de confirmação de recebimento de `A2` a `A8`.

Esses recursos podem ser propostos como evolução, mas exigem alteração coordenada do firmware e da IHM.

### 10.18 Separe eventos de diagnóstico

O código fornecido contém mensagens como:

```text
Modalidade:
Inicio da pausa:
Fim da pausa
passei aqui!
```

Elas auxiliam a depuração, mas não fazem parte dos eventos funcionais documentados neste protocolo.

Evite misturá-las às mensagens utilizadas pela IHM, principalmente entre a identificação da dificuldade e a linha com seu valor.

Uma opção é habilitar os diagnósticos por uma definição de compilação separada.

Mensagens repetitivas também ocupam a comunicação serial e podem interferir na temporização.

### 10.19 Habilitação das mensagens

O firmware de referência utiliza:

```cpp
#define IHM
```

E condiciona diversas transmissões com:

```cpp
#ifdef IHM
Serial.println("Partida inicializada");
#endif
```

Essa técnica permite habilitar os eventos destinados à IHM durante a compilação.

> Confira todas as transmissões: no código fornecido, algumas mensagens de diagnóstico não estão protegidas por essa condição.

Desabilitar as mensagens não deve desabilitar as regras básicas do jogo.

### 10.20 Validação da comunicação

- [ ] A comunicação utiliza 19200 bit/s.
- [ ] Cada evento enviado termina uma linha.
- [ ] A inicialização é enviada por partida, não por rodada.
- [ ] A dificuldade é transmitida em duas linhas consecutivas.
- [ ] Os quatro canais possuem eventos `On` e `Off`.
- [ ] As respostas incluem o sufixo `R`.
- [ ] O canal transmitido corresponde ao acionado.
- [ ] `Off R` precede `G On` em uma resposta errada.
- [ ] `G Off` é enviado após terminar a sinalização de derrota.
- [ ] Um tempo esgotado não gera resposta fictícia.
- [ ] Os comandos são validados sem bloquear o jogo.
- [ ] O momento de aplicação de `A2` a `A8` está documentado.
- [ ] O jogo básico funciona sem a IHM conectada.

> Feche o Monitor Serial antes de utilizar a IHM, pois os dois programas disputam a mesma porta.

## 11. Modalidade alternada: etapa avançada

Implemente primeiro o jogo individual.

Depois, desenvolva a disputa alternada com 2 a 8 jogadores, utilizando os comandos documentados.

Antes de programar, defina:

- Quando os jogadores trocam de turno.
- Se compartilham a mesma sequência.
- O que acontece com a rodada após uma eliminação.
- Como identificar os jogadores ativos.
- Quando a máquina vence.
- Como iniciar outra sessão.
- Quais decisões pertencem ao firmware e quais pertencem à IHM.

A versão fornecida contém uma implementação parcial: o comando de jogadores é consultado após uma derrota, e existem esperas e encerramentos bloqueantes.

Esses trechos são pontos de evolução. Não é obrigatório reproduzir suas limitações.

Se as regras exigirem novos comandos ou eventos, documente-os e adapte a IHM antes de considerar a integração concluída.

## 12. Sequência sugerida de desenvolvimento

1. Validar sensores e LEDs.
2. Testar os sons dos quatro canais.
3. Sortear e apresentar uma sequência.
4. Receber e comparar uma resposta.
5. Implementar rodadas crescentes.
6. Acrescentar o tempo limite.
7. Implementar derrota e vitória.
8. Selecionar e salvar a dificuldade.
9. Acrescentar o protocolo serial.
10. Testar com a IHM.
11. Desenvolver a modalidade alternada.

> Teste uma etapa antes de acrescentar a próxima.

## 13. Checklist geral

- [ ] Cada pad está associado ao LED correto.
- [ ] Um toque mantido não gera respostas repetidas.
- [ ] A sequência permanece a mesma durante a partida.
- [ ] Cada rodada acrescenta um elemento.
- [ ] As durações seguem a posição do elemento.
- [ ] O tempo limite é aplicado a cada próxima resposta.
- [ ] Os quatro níveis possuem os limites corretos.
- [ ] A dificuldade é recuperada da EEPROM.
- [ ] A derrota ocorre por erro ou tempo esgotado.
- [ ] A vitória exige concluir a última rodada.
- [ ] Existe um procedimento documentado para nova partida.
- [ ] Os eventos seriais respeitam o formato e a ordem.
- [ ] A IHM distingue apresentação e resposta.
- [ ] O jogo funciona sem a IHM.
- [ ] O equipamento funciona após desligar e ligar.

## 14. Entregáveis

Apresente:

- Código-fonte organizado e comentado.
- Instruções de compilação e gravação.
- Mapa das entradas e saídas.
- Descrição dos estados do jogo.
- Registro dos testes.
- Exemplos das mensagens transmitidas e recebidas.
- Documentação de qualquer alteração no protocolo.
- Limitações e melhorias propostas.

## 15. Desafios adicionais

Depois de concluir a versão básica, investigue:

- Substituir esperas bloqueantes por controle com `millis()`.
- Receber comandos durante diferentes estados do jogo.
- Implementar nova partida sem reiniciar o microcontrolador.
- Melhorar o tratamento de sensores simultâneos.
- Organizar canais, LEDs e frequências em tabelas.
- Reduzir o uso de memória.
- Criar uma versão documentada do protocolo com eventos explícitos de rodada e vitória.

Qualquer alteração no protocolo deve preservar a compatibilidade existente ou ser acompanhada da atualização da IHM.

---

**Proposta didática:** observar, compreender, implementar e testar.

O firmware compilado permite conhecer o comportamento do equipamento. Seu desafio é construir uma implementação que consiga explicar, validar e melhorar.

**LPA — Prof. Arnaldo de Matos Gomes**
