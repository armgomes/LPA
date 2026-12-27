# Desafio de Hardware — Adaptação para Texas Instruments

## 1. Objetivo

Desenvolver uma interface que permita conectar o hardware do Piano
e Caixa de Música a um microcontrolador Texas Instruments estudado
na disciplina de Sistemas Digitais.

Este desafio é independente do desenvolvimento do firmware para
Arduino. Você pode concluir primeiro o projeto com o Arduino
original e realizar esta adaptação posteriormente.

O resultado desta etapa será um hardware eletricamente compatível,
documentado e validado com programas simples de teste.

A implementação completa do Piano na plataforma Texas Instruments
fica como uma etapa futura.

## 2. Materiais de referência

Utilize:

- O esquemático do Piano e Caixa de Música.
- Os arquivos de fabricação e montagem do projeto.
- O datasheet do microcontrolador escolhido.
- O manual e o esquemático da placa de desenvolvimento.
- Os datasheets dos componentes utilizados na interface.

## 3. Identifique a plataforma

Preencha antes de iniciar:

| Informação | Preenchimento pelo aluno |
|---|---|
| Microcontrolador Texas Instruments | |
| Placa de desenvolvimento | |
| Tensão de alimentação | |
| GPIOs disponíveis | |
| Recursos de temporização disponíveis | |
| Ferramenta de programação e depuração | |

Para este desafio, utilize uma plataforma com microcontrolador
alimentado em **3,3 Vcc**, respeitando as condições do fabricante.

> **Atenção:** alimentação de 3,3 V não significa tolerância a 5 V
> nos pinos. Confira as características de cada GPIO e de sua
> configuração no datasheet.

## 4. Preserve as conexões do projeto

As identificações D2, D3 e demais números abaixo pertencem ao
Arduino. Elas não correspondem automaticamente aos pinos do
microcontrolador Texas Instruments.

Escolha os novos pinos e documente a correspondência:

| Sinal | Arduino original | Função | Pino Texas escolhido |
|---|---|---|---|
| Dó | D10 | Entrada de tecla | |
| Ré | D9 | Entrada de tecla | |
| Mi | D8 | Entrada de tecla | |
| Fá | D7 | Entrada de tecla | |
| Sol | D6 | Entrada de tecla | |
| Lá | D5 | Entrada de tecla | |
| Si | D4 | Entrada de tecla | |
| Dó agudo | D3 | Entrada de tecla | |
| SEL | D11 | Seleção de modo | |
| Áudio | D12 | Comando do circuito de áudio | |
| LED de indicação | D13 | Indicação de modo | |
| Dados RGB | D2 | Controle dos LEDs endereçáveis | |

Confira a posição física dos contatos nos conectores.

Considere as funções alternativas dos pinos, especialmente para
temporizadores, PWM, programação e depuração.

> Não conecte duas saídas entre si. O Arduino original deve ser
> removido ou eletricamente isolado dos sinais que serão comandados
> pelo novo microcontrolador.

## 5. Planeje a alimentação

Identifique:

- Quais circuitos precisam de 5 V.
- Quais circuitos podem operar em 3,3 V.
- A corrente exigida por cada circuito.
- A capacidade das fontes e dos reguladores.
- A referência comum de GND.
- As condições com apenas uma das placas energizada.

Não conecte diretamente saídas de fontes ou reguladores.

Se houver alimentação USB em mais de uma placa, analise o risco
de alimentação reversa.

> Um conector com alimentação de 5 V não indica que os GPIOs da
> placa aceitam sinais de 5 V.

## 6. Analise os níveis elétricos

Complete a tabela:

| Interface | Sentido | Tensão na origem | Limites no destino | Adaptação |
|---|---|---|---|---|
| Teclas | Hardware → microcontrolador | | | |
| SEL | Hardware → microcontrolador | | | |
| Áudio | Microcontrolador → hardware | | | |
| LED de indicação | Microcontrolador → hardware | | | |
| Dados RGB | Microcontrolador → LEDs | | | |

Para cada sinal, confira:

- Tensão máxima permitida.
- Limites de reconhecimento de nível baixo e alto.
- Níveis de saída garantidos sob carga.
- Corrente permitida por pino e por grupo de pinos.
- Comportamento com o dispositivo desligado.

Use as condições recomendadas de operação no dimensionamento.
Os limites absolutos máximos não são valores normais de trabalho.

## 7. Adapte as entradas

No projeto de referência, as teclas e SEL são reconhecidos como
acionados em nível alto.

Confira no esquemático:

- A tensão presente com o botão solto.
- A tensão presente com o botão pressionado.
- Os resistores de polarização existentes.
- A necessidade de tratamento dos repiques.

Quando necessário, desenvolva a conversão para 3,3 V.

Justifique a solução escolhida, como:

- Alteração da alimentação dos resistores de polarização,
  quando compatível com o circuito.
- Divisor resistivo para entrada unidirecional, considerando
  carga e temporização.
- Buffer ou conversor de nível apropriado.

> Um resistor em série, isoladamente, não garante conversão de
> 5 V para 3,3 V.

## 8. Adapte o comando de áudio

Analise o circuito de áudio e verifique se uma saída de 3,3 V
consegue acioná-lo corretamente.

Confira:

- Corrente exigida do GPIO.
- Tensões de comando.
- Polarização dos componentes.
- Necessidade de alterar resistores ou o estágio de interface.

Apresente os cálculos das alterações.

> Não conecte o alto-falante diretamente ao microcontrolador.
> Utilize o estágio de acionamento adequado.

## 9. Analise os indicadores luminosos

O LED D13 e os três LEDs RGB da referência pertencem à placa
Arduino utilizada no projeto. A placa Texas Instruments pode
não possuir indicadores equivalentes.

Escolha entre:

- Utilizar os indicadores existentes na nova placa.
- Acrescentar indicadores externos.
- Desenvolver uma alternativa aprovada pelo professor.

Para LEDs discretos, dimensione os resistores limitadores.

Para LEDs endereçáveis, identifique:

- Modelo exato.
- Tensão de alimentação.
- Níveis lógicos da entrada de dados.
- Temporização do protocolo.
- Necessidade de conversão de nível.

> Não presuma que um sinal de 3,3 V será reconhecido por um LED
> alimentado em 5 V. Demonstre a compatibilidade pelo datasheet.

## 10. Construa a interface

Desenvolva um adaptador, chicote ou placa que permita conectar
a nova plataforma ao hardware do Piano.

Inclua:

- Identificação de todos os sinais.
- Indicação das tensões.
- Orientação dos conectores.
- Conversores de nível necessários.
- Pontos acessíveis para medição.

Preserve a correspondência elétrica dos sinais do projeto
original, mesmo que os números dos pinos sejam diferentes.

## 11. Valide por etapas

Não é necessário implementar o firmware completo do Piano
para validar o hardware.

Utilize programas simples de teste para:

1. Ler uma tecla por vez.
2. Ler SEL.
3. Acender cada indicador.
4. Gerar uma frequência conhecida no circuito de áudio.
5. Testar os LEDs endereçáveis, quando utilizados.

Antes de conectar os sinais ao microcontrolador:

- Confira continuidade e ausência de curto-circuito.
- Meça as alimentações.
- Verifique os níveis das entradas.

Durante os testes:

- Meça as tensões com teclas soltas e pressionadas.
- Confira a frequência e a amplitude do comando de áudio.
- Verifique a forma de onda dos LEDs endereçáveis.
- Compare os resultados com os limites dos componentes.

Registre o instrumento utilizado, os valores esperados e os
valores medidos.

## 12. Entregáveis

- Esquemático da interface.
- Mapa de conexões entre as duas plataformas.
- Lista de componentes.
- Cálculos das adaptações.
- Fotografias da montagem.
- Programas simples utilizados nos testes.
- Tabela de medições.
- Instruções de alimentação e conexão.
- Limitações e pendências identificadas.

## 13. Checklist final

- [ ] O microcontrolador e a placa estão identificados.
- [ ] A alimentação de 3,3 V foi validada.
- [ ] As linhas de 5 V estão identificadas.
- [ ] Nenhum GPIO recebe tensão incompatível.
- [ ] Os limites de corrente são respeitados.
- [ ] Não existe conflito entre saídas.
- [ ] A alimentação reversa foi analisada.
- [ ] As oito teclas podem ser lidas.
- [ ] SEL pode ser lido.
- [ ] O circuito de áudio responde ao comando.
- [ ] Os indicadores foram testados.
- [ ] O mapa de conexões está documentado.

## 14. Próxima etapa

Com o hardware validado, desenvolva o firmware completo para
o microcontrolador Texas Instruments.

Utilize os requisitos funcionais do guia de firmware como
referência e substitua os recursos específicos do Arduino
pelos equivalentes da nova plataforma.

O arquivo compilado para Arduino não é compatível com o
microcontrolador Texas Instruments.

---

**LPA — Prof. Arnaldo de Matos Gomes**
