# Sprint 6 – Sistema de Lembretes

## Objetivo
A Sprint 6 teve como objetivo integrar o sistema de notificações ao ciclo de medicação do aplicativo Já Tomei.

O principal desafio desta etapa foi garantir que os lembretes não funcionassem apenas como notificações isoladas, mas acompanhassem automaticamente o estado da cartela cadastrada pela usuária.

---

## Sistema de notificações

O aplicativo utiliza o sistema de alarmes do Android para programar os lembretes da medicação.

A estrutura de notificações foi organizada utilizando componentes responsáveis pelo agendamento, recebimento e exibição dos lembretes.

Entre os principais componentes utilizados estão:

- `MedicationReminderManager`
- `ReminderScheduler`
- `ReminderReceiver`
- `NotificationHelper`

O `ReminderScheduler` é responsável pelo agendamento dos alarmes.

O `ReminderReceiver` recebe o evento disparado pelo Android no horário programado.

O `NotificationHelper` é responsável pela criação e exibição da notificação para a usuária.

O `MedicationReminderManager` integra o sistema de lembretes com as regras do ciclo de medicação.

---

## Agendamento dos lembretes

Quando existe um ciclo cadastrado, o aplicativo identifica o próximo dia válido para a medicação e programa o lembrete correspondente.

O sistema considera:

- data de início da cartela;
- quantidade de comprimidos;
- período de pausa;
- horário configurado;
- data atual;
- estado atual do ciclo.

Dessa forma, o lembrete não é simplesmente repetido a cada 24 horas. O próximo horário é calculado de acordo com o ciclo cadastrado.

---

## Confirmação da medicação

Após a usuária confirmar que tomou o medicamento, a confirmação é registrada pelo aplicativo.

Em seguida, o sistema calcula o próximo dia válido da medicação e realiza um novo agendamento.

Exemplo:

Medicação configurada para:

`27/08/2026 às 11:36`

Após a confirmação, o próximo lembrete é programado para:

`28/08/2026 às 11:36`

Esse processo permite que o sistema acompanhe diariamente a cartela.

---

## Adiamento do lembrete

A função **Adiar lembrete** permite criar um novo lembrete para alguns minutos depois do horário atual.

Durante os testes, foi validado que o novo alarme é registrado corretamente pelo Android e a notificação é apresentada no novo horário.

O adiamento fica disponível apenas quando existe uma medicação ativa que ainda não foi confirmada.

---

## Funcionamento em segundo plano

O sistema foi testado com o aplicativo fora da tela principal e continuou apresentando as notificações normalmente.

Isso permite que a usuária receba o lembrete sem precisar manter o aplicativo aberto.

---

## Reinicialização do dispositivo

Também foi realizado um teste com reinicialização do dispositivo.

O aplicativo foi fechado e o emulador Android foi reiniciado antes do horário programado.

A notificação foi apresentada normalmente no horário esperado, confirmando a continuidade do agendamento nesse cenário testado.

---

## Atualização da Home

Durante os testes também foi necessário garantir que a interface acompanhasse alterações de data.

Ao retornar ao aplicativo, a Home atualiza o estado atual do ciclo.

Isso permite atualizar:

- dia atual;
- status do calendário;
- número do comprimido;
- período de pausa;
- disponibilidade do botão de confirmação;
- disponibilidade do adiamento;
- próxima medicação.

---

## Período de pausa

Um dos principais testes da Sprint foi a transição entre o final da cartela e o período de pausa.

No cenário validado, após o último comprimido o aplicativo entrou automaticamente na pausa.

Durante esse período:

- o botão **Já tomei!** fica desabilitado;
- o botão **Adiar lembrete** fica desabilitado;
- não são programados lembretes para os dias de pausa;
- a interface informa o dia atual da pausa;
- a próxima medicação corresponde ao início da próxima cartela.

Foi utilizado um ciclo de 21 comprimidos com 7 dias de pausa.

Após o término da cartela em 30/09/2026, o sistema identificou corretamente o período de pausa e programou a próxima medicação para:

`08/10/2026 às 11:30`

O alarme registrado pelo Android também foi verificado através do ADB.

---

## Exclusão do ciclo

Também foi validado o comportamento do aplicativo após a exclusão de uma cartela.

Depois da exclusão:

- o calendário deixa de apresentar os dias do ciclo;
- a Home informa que nenhum ciclo está cadastrado;
- o botão **Já tomei!** fica desabilitado;
- o botão **Adiar lembrete** fica desabilitado;
- o próximo alarme programado é cancelado.

A Home passa a apresentar:

`Nenhum ciclo cadastrado`

e:

`Configure sua cartela`

---

## Validação através do ADB

Além dos testes visuais, os alarmes foram analisados utilizando ferramentas do Android Debug Bridge (ADB).

Foi utilizado o comando:

```powershell
adb shell dumpsys alarm