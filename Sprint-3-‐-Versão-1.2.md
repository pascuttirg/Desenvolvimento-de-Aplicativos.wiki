Nesta etapa foi desenvolvida a primeira funcionalidade completa do aplicativo "Já Tomei", permitindo que as informações do ciclo contraceptivo sejam cadastradas, validadas e armazenadas permanentemente no dispositivo.

Inicialmente foi implementada a persistência de dados utilizando o Room Database, criando toda a estrutura necessária para armazenamento local das informações, incluindo Entity, DAO, Database, Repository e ViewModel, seguindo a arquitetura MVVM adotada para o projeto.

Na sequência foi desenvolvida a tela de configuração do ciclo contraceptivo, permitindo ao usuário informar a data de início da cartela, quantidade de comprimidos ativos, dias de pausa, horário diário do lembrete e intervalo para repetição das notificações. Também foram implementadas validações dos dados informados, impedindo o salvamento de informações inválidas.

Após a implementação da persistência, foi realizada a integração entre a interface e o banco de dados, permitindo que as configurações cadastradas sejam recuperadas automaticamente sempre que o aplicativo for aberto novamente. Dessa forma, o usuário não precisa realizar um novo cadastro a cada utilização do aplicativo.

Durante esta Sprint também foram realizados testes funcionais para validar o cadastro, edição e recuperação automática das informações, garantindo o correto funcionamento da persistência local dos dados.

Além do desenvolvimento da aplicação, também foi iniciada a organização da documentação do projeto no GitHub, incluindo controle de versões, roadmap de desenvolvimento, changelog e atualização do README para acompanhar a evolução da aplicação ao longo das Sprints.

Resultado da Sprint
Implementação do Room Database;
Criação da arquitetura Repository + ViewModel;
Desenvolvimento da tela de cadastro do ciclo contraceptivo;
Implementação da persistência local dos dados;
Validação das informações informadas pelo usuário;
Recuperação automática das configurações ao abrir o aplicativo;
Testes funcionais da persistência local;
Atualização do README com roadmap, changelog e controle de versões.