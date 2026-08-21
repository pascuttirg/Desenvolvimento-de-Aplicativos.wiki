# Sprint 5 - Lembretes, confirmação e histórico

Na Sprint 5 foi implementada uma das principais funcionalidades do aplicativo: o sistema de lembretes para a tomada do anticoncepcional.

Foi criado o sistema de notificações utilizando o WorkManager. O aplicativo utiliza as informações configuradas no ciclo para programar os lembretes no horário definido pela usuária.

As notificações respeitam os dias ativos do ciclo e não devem ser enviadas durante os dias de pausa. Também foi implementada a opção de adiar o lembrete utilizando o intervalo definido nas configurações do ciclo.

Além dos lembretes, foi implementada a confirmação da tomada. Ao selecionar "Já tomei!", a usuária é direcionada para uma tela de confirmação, onde pode confirmar ou cancelar a ação.

As confirmações são armazenadas no banco de dados Room. Dessa forma, o aplicativo consegue manter o registro mesmo depois de ser fechado e aberto novamente.

Depois que uma medicação é confirmada, o dia correspondente passa a aparecer como tomado no calendário e o botão da tela inicial muda para "Tomado hoje ✓", ficando desabilitado para evitar uma nova confirmação.

Também foi implementado o histórico real da medicação. A tela permite navegar entre os meses e apresenta um resumo contendo:

- quantidade de dias tomados;
- quantidade de dias não confirmados;
- percentual de adesão.

Os registros também são apresentados individualmente. Os dias podem aparecer como "Tomado", "Pendente" ou "Não confirmado".

O dia atual permanece como pendente enquanto não houver confirmação. Caso o dia termine sem confirmação, ele passa automaticamente para "Não confirmado". Os dias futuros não são considerados no cálculo da adesão.

Durante os testes também foi identificado que uma notificação poderia ser enviada mesmo após a medicação ter sido confirmada caso o Worker já estivesse em execução. Para corrigir isso, o ReminderWorker passou a consultar o banco antes de enviar a notificação. Caso já exista uma confirmação para o dia atual, a notificação não é exibida.

Foram realizados testes alterando a data do emulador para verificar a mudança dos estados entre dias. Também foram testados o armazenamento das confirmações, atualização do calendário, histórico mensal, cálculo da adesão e funcionamento das notificações.

Ao final da Sprint 5, o fluxo principal do aplicativo passou a funcionar de forma integrada:

Configuração do ciclo → cálculo dos dias → lembrete → confirmação → armazenamento → atualização do calendário → histórico.