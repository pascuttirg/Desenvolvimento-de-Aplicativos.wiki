Nesta etapa foi realizada a integração entre o calendário da tela principal e as informações reais do ciclo contraceptivo cadastradas pela usuária, substituindo os dados fictícios utilizados anteriormente durante o desenvolvimento inicial da interface.

A partir das informações armazenadas no Room Database, o aplicativo passou a calcular automaticamente os dias em que a medicação deve ser utilizada e os períodos de pausa entre as cartelas. O calendário também passou a projetar automaticamente os próximos ciclos, permitindo visualizar o comportamento da cartela nos meses seguintes sem necessidade de novos cadastros.

Também foi implementada a navegação entre os meses do calendário e foram adicionados diferentes indicadores visuais para facilitar a identificação dos dias ativos da medicação, dias de pausa, data atual, dias anteriores ao início do ciclo e datas externas ao mês exibido.

O card de informações da tela principal também foi aprimorado, passando a utilizar os dados reais do ciclo para apresentar a próxima medicação e o status atual da cartela. Durante o período ativo, o aplicativo consegue identificar o número do comprimido correspondente ao dia atual, enquanto durante a pausa é possível identificar qual dia da pausa está sendo realizado. Caso o ciclo ainda não tenha iniciado, o aplicativo apresenta essa informação diretamente ao usuário.

Por fim, foram ampliados os testes unitários responsáveis pela validação do cálculo do ciclo contraceptivo, incluindo os principais pontos de transição entre o último comprimido, início da pausa, término da pausa e início automático da próxima cartela. Ao final da Sprint, foram realizados 13 testes unitários com sucesso.

## Resultado da Sprint

- Integração do calendário com os dados reais do ciclo;
- Geração automática dos dias ativos da cartela;
- Identificação automática dos períodos de pausa;
- Projeção automática das próximas cartelas;
- Navegação entre os meses do calendário;
- Implementação dos indicadores visuais dos diferentes estados;
- Melhoria da legenda do calendário;
- Cálculo automático da próxima medicação;
- Exibição dinâmica do status atual da cartela;
- Identificação do número do comprimido atual;
- Identificação do dia atual da pausa;
- Ampliação dos testes unitários para 13 testes aprovados.

## Próxima Sprint - Versão 1.4

Na próxima etapa será iniciada a implementação do sistema de notificações do aplicativo. Os lembretes deverão ser enviados automaticamente no horário configurado pela usuária durante os dias ativos da cartela e interrompidos durante os períodos de pausa.

Também será iniciada a implementação da função de adiamento do lembrete, permitindo que uma nova notificação seja enviada após o intervalo previamente configurado pela usuária.