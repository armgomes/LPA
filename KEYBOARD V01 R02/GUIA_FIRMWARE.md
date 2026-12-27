# Piano e Caixa de Música — Guia para desenvolver o firmware

Este roteiro apresenta dicas para você construir seu próprio firmware a partir do hardware do projeto e dos arquivos de músicas fornecidos.

O objetivo é desenvolver a solução por etapas, testando cada função antes de avançar.

## 1. O desafio

Implemente dois modos de funcionamento:

- **Piano:** cada uma das oito teclas reproduz uma nota.
- **Caixa de Música:** cada tecla inicia a reprodução de uma música.

Ao ligar, o equipamento deve iniciar no modo **Piano**. O botão **SEL** alterna entre os dois modos.

Utilize o firmware da [Central de Firmware LPA](https://armgomes.github.io/LPA/) para observar o comportamento de referência.

> **Atenção:** confira a versão do hardware e suas ligações antes de programar. Utilize o circuito de áudio previsto no projeto; um alto-falante não deve ser conectado diretamente ao pino do microcontrolador.

## 2. Conheça as entradas e saídas

Localize os sinais no esquemático:

| Sinal | Pino Arduino | Função |
|---|---|---|
| Dó | D10 | Primeira tecla |
| Ré | D9 | Segunda tecla |
| Mi | D8 | Terceira tecla |
| Fá | D7 | Quarta tecla |
| Sol | D6 | Quinta tecla |
| Lá | D5 | Sexta tecla |
| Si | D4 | Sétima tecla |
| Dó agudo | D3 | Oitava tecla |
| SEL | D11 | Seleção do modo |
| Áudio | D12 | Saída para o circuito de áudio |
| LED | D13 | Indicação do modo |
| LEDs RGB | D2 | Dados dos três LEDs endereçáveis |

No firmware de referência, uma entrada em nível **HIGH** indica acionamento.

Confira no esquemático como as entradas são mantidas em nível definido quando as teclas estão soltas. Configure explicitamente todas as entradas e saídas em `setup()`.

> **Dica:** a escolha entre `INPUT` e `INPUT_PULLUP` deve respeitar o circuito. Ativar o resistor interno de pull-up pode alterar a lógica esperada.

### Teste da etapa

Faça o LED D13 responder ao acionamento de uma tecla, antes de acrescentar o som.

## 3. Produza o primeiro som

Investigue a função `tone()` e identifique como definir:

- O pino de saída.
- A frequência do som.
- A duração da emissão.

Investigue também a função `noTone()`.

### Teste da etapa

Produza um som curto na saída D12 e confirme seu funcionamento no circuito de áudio.

## 4. Desenvolva o modo Piano

Associe as teclas às seguintes notas:

| Tecla | Nota | Constante de referência |
|---|---|---|
| Dó | Dó da quarta oitava | `NOTE_C4` |
| Ré | Ré da quarta oitava | `NOTE_D4` |
| Mi | Mi da quarta oitava | `NOTE_E4` |
| Fá | Fá da quarta oitava | `NOTE_F4` |
| Sol | Sol da quarta oitava | `NOTE_G4` |
| Lá | Lá da quarta oitava | `NOTE_A4` |
| Si | Si da quarta oitava | `NOTE_B4` |
| Dó agudo | Dó da quinta oitava | `NOTE_C5` |

As constantes de frequência podem ser organizadas em um arquivo chamado `pitches.h`. Confira se ele acompanha os arquivos fornecidos e se está acessível ao seu sketch.

Na versão de referência:

- Cada acionamento inicia uma nota com duração de **300 ms**.
- O programa aguarda a liberação da tecla antes de continuar a leitura.
- Apenas uma nota é emitida por vez.

> **Dica:** organize a reprodução de uma nota em uma função. Isso evita repetir o mesmo procedimento para as oito teclas.

### Teste da etapa

Mantenha uma tecla pressionada. O som deve terminar após o tempo definido, sem repetir continuamente enquanto a tecla estiver acionada.

## 5. Implemente a seleção de modo

Crie uma variável para representar o modo de funcionamento.

O comportamento esperado é:

1. Iniciar no modo Piano.
2. Alterar para Caixa de Música ao pressionar SEL.
3. Retornar ao Piano no próximo acionamento de SEL.

> **Dica:** diferencie uma tecla mantida pressionada de um novo acionamento. Uma única pressão em SEL deve provocar somente uma troca de modo.

Considere também os repiques do contato, caso não sejam tratados pelo hardware.

### Teste da etapa

Pressione e segure SEL. O modo deve mudar somente uma vez. Solte e pressione novamente para retornar.

## 6. Sinalize o modo selecionado

Utilize as indicações da versão de referência:

| Modo | LED D13 | LEDs RGB |
|---|---|---|
| Piano | Aceso | LED físico 3 branco; demais apagados |
| Caixa de Música | Apagado | LED físico 1 branco; demais apagados |

Os três LEDs RGB são endereçáveis e recebem dados pelo pino D2.

A referência utiliza:

- Biblioteca **Adafruit NeoPixel**.
- Três LEDs.
- Configuração `NEO_GRB + NEO_KHZ800`.
- Brilho global igual a **10**.

### Índices dos LEDs

Os índices da biblioteca começam em zero. A correspondência utilizada no projeto é:

| Índice da biblioteca | LED físico |
|---|---|
| `0` | LED 3 |
| `1` | LED 2 |
| `2` | LED 1 |

> **Dica:** inicialize a biblioteca uma vez em `setup()`. Depois, defina as cores e envie a atualização aos LEDs quando necessário.

### Teste da etapa

Acenda cada LED individualmente para conferir sua posição. Depois, teste as indicações dos dois modos.

## 7. Entenda os arquivos das músicas

Os arquivos `.h` fornecidos nesta pasta contêm dados para reprodução.

Antes de utilizá-los, identifique:

- O vetor de notas ou frequências.
- O vetor de durações.
- A quantidade de elementos de cada vetor.
- A representação utilizada para pausas.
- As dependências de constantes definidas em outros arquivos.

Cada posição do vetor de notas deve corresponder à mesma posição do vetor de durações.

> **Atenção:** os dois vetores precisam ter a mesma quantidade de elementos.

Inclua inicialmente apenas uma música. Acrescente as demais depois que a reprodução estiver funcionando.

Utilize os dados fornecidos, preservando os créditos e as condições de uso indicados em cada arquivo.

## 8. Desenvolva a reprodução de uma música

Crie uma função que receba:

- A quantidade de elementos.
- O vetor de notas.
- O vetor de durações.

A função deve percorrer os vetores em ordem e reproduzir cada elemento.

### Cálculo da duração

O firmware de referência utiliza:

```text
tempo em milissegundos = 1000 / valor absoluto da duração
```

Quando o valor da duração é negativo, o tempo calculado aumenta em **50%**, representando uma nota pontuada.

O intervalo entre os inícios das notas corresponde a aproximadamente **1,30 vez** a duração calculada. Assim, existe uma pequena separação entre os sons.

Essa é a convenção de tempo adotada pelo firmware de referência; ela não implementa um ajuste explícito de andamento em BPM.

### Cuidados

- Não utilize zero como divisor.
- Nas pausas, mantenha a saída sem som durante o tempo correspondente.
- Evite acessar posições além do final dos vetores.
- Confira se os tipos dos parâmetros são compatíveis com os vetores fornecidos.

> **Dica:** calcule a quantidade de elementos onde o vetor está declarado. Uma função que recebe um vetor como parâmetro não consegue descobrir seu tamanho usando apenas `sizeof()`.

### Teste da etapa

Reproduza uma música e confira se ela termina corretamente, sem travamentos ou sons extras no final.

## 9. Associe as músicas às teclas

A versão de referência utiliza:

| Tecla | Arquivo |
|---|---|
| Dó | `Beethoven.h` |
| Ré | `Mozart.h` |
| Mi | `Bach.h` |
| Fá | `Pachelbel.h` |
| Sol | `Wagner.h` |
| Lá | `Beethoven2.h` |
| Si | `Mozart2.h` |
| Dó agudo | `Vivaldi.h` |

Confira dentro de cada arquivo os nomes exatos dos vetores.

Os demais arquivos disponíveis podem ser utilizados em atividades futuras, observadas suas condições de uso.

### Teste da etapa

No modo Caixa de Música, acione cada tecla separadamente e confira a seleção.

## 10. Organize o programa

Uma organização possível é:

- **Definições:** pinos, constantes e arquivos incluídos.
- **Inicialização:** configuração das entradas, saídas e LEDs.
- **Laço principal:** leitura de SEL e execução do modo selecionado.
- **Funções auxiliares:** reprodução de nota, reprodução de música e indicação luminosa.

Escolha nomes claros e comente as decisões que ajudem outra pessoa a compreender sua solução.

> **Dica:** implemente uma etapa por vez. Quando surgir um problema, volte ao último teste que funcionou.

## 11. Checklist de validação

- [ ] O equipamento inicia no modo Piano.
- [ ] As oito teclas reproduzem as notas esperadas.
- [ ] Uma tecla mantida pressionada não provoca repetição contínua.
- [ ] Cada acionamento de SEL provoca uma única troca de modo.
- [ ] O LED D13 indica corretamente o modo.
- [ ] Os LEDs RGB indicam corretamente o modo.
- [ ] Cada tecla seleciona a música correspondente.
- [ ] As pausas são respeitadas.
- [ ] Todas as músicas terminam sem travar.
- [ ] O equipamento volta a funcionar após desligar e ligar.

## 12. Desafios adicionais

Depois de concluir a versão básica, escolha uma melhoria:

- Permitir interromper uma música com SEL.
- Substituir esperas bloqueantes por controle de tempo com `millis()`.
- Evitar que uma música reinicie se a tecla continuar pressionada ao final.
- Implementar ajuste de andamento.
- Organizar pinos e notas em vetores para reduzir repetições.
- Investigar o consumo de SRAM e o armazenamento de dados constantes na memória de programa.

Na versão de referência, a reprodução da música bloqueia a leitura das teclas e de SEL até terminar. Eliminar esse bloqueio é um próximo passo de desenvolvimento.

---

**Proposta didática:** observar, compreender, implementar e testar.

O firmware compilado permite conhecer o comportamento do equipamento. Seu desafio é construir e explicar a própria solução.

**LPA — Prof. Arnaldo de Matos Gomes**
