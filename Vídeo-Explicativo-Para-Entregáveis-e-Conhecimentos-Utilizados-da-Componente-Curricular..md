### CAMILA HUANG 10419606
### XUANJUN JIN 10436456
## LINK DO VÍDEO

https://youtu.be/1C96l6AnfMk?si=fviujn6_dP9v7MpN

## Introdução

O projeto da Rede Mais Social tem como objetivo permitir o cadastro e a aprovação de voluntários na plataforma. Durante o desenvolvimento, foram aplicados princípios da Programação Orientada a Objetos (POO) e técnicas de modelagem de banco de dados.
Este relatório descreve os entregáveis principais e como cada um deles reflete as teorias da POO, garantindo organização, modularidade e persistência das informações.

## Entregável 1 – Diagrama de Classes de Domínio Revisado

O Diagrama de Classes de Domínio representa a estrutura conceitual do sistema e foi desenvolvido aplicando os seguintes conceitos:

Classes e Objetos:
As principais classes identificadas foram Candidato, Voluntário, ONG, Campanha, Perfil, Habilidade e RepresentanteRMS.
Cada classe define as propriedades e comportamentos de um tipo de entidade do sistema, enquanto os objetos representam instâncias reais, como um voluntário específico cadastrado.

Atributos e Métodos:
Os atributos descrevem as características das classes (ex.: nome, e-mail, CPF, status).
Os métodos definem as ações que as classes executam (ex.: validarEmail(), aprovarCandidato(), atualizarPerfil()).

Encapsulamento:
Foi aplicado para proteger os dados, garantindo que as informações só sejam alteradas por meio de métodos controlados, mantendo a integridade das regras de negócio.

Herança e Polimorfismo:
A classe Candidato possui duas subclasses: Pessoa Física e Pessoa Jurídica.
Essa relação de herança permite o reaproveitamento de atributos e métodos, enquanto o polimorfismo garante que as subclasses possam redefinir comportamentos específicos, como a validação de CPF ou CNPJ.

Mensagens:
A troca de informações entre classes, como o envio de e-mails de validação ou notificações, é realizada através de mensagens.
Isso mostra a interação entre os objetos e o fluxo de comunicação no sistema.

## Modelo Entidade-Relacionamento (MER)

O MER foi originado do mapeamento objeto-relacional a partir do diagrama de classes, traduzindo o modelo conceitual para o modelo lógico do banco de dados.

Mapeamento Objeto-Relacional:
Cada classe foi convertida em uma entidade (tabela) e as associações foram transformadas em relacionamentos com chaves primárias e estrangeiras.
Exemplo:

Voluntário → tabela TB_VOLUNTARIO

Habilidade → tabela TB_HABILIDADE

Associação N:N → tabela TB_VOLUNTARIO_HABILIDADE

Integridade e Normalização:
Foram aplicadas regras de integridade referencial, chaves primárias, estrangeiras e restrições de unicidade.
A normalização até a terceira forma normal (3FN) foi utilizada para evitar redundâncias e inconsistências.

Persistência de Estado:
O banco armazena o estado do voluntário durante todo o processo (ex.: “Aguardando Validação”, “Aprovado”, “Rejeitado”), mantendo as informações salvas mesmo após o encerramento da sessão.

## Script de Construção do Banco de Dados

O Script de Construção do Banco de Dados implementa fisicamente o MER, criando as tabelas, restrições e índices necessários para o funcionamento do sistema.

Estrutura do Script:
O script contém instruções para criação de tabelas, chaves primárias, estrangeiras, índices e constraints (NOT NULL, UNIQUE, CHECK).
Também define os tipos de dados e os relacionamentos entre as entidades.

Concorrência:
Foram consideradas práticas de controle de concorrência para evitar conflitos de gravação quando múltiplos usuários realizam operações simultâneas, garantindo a consistência dos dados.

Persistência:
O banco foi configurado para garantir a persistência dos dados, de modo que todas as alterações feitas pelo sistema sejam armazenadas permanentemente.

## Aplicação das Teorias da Programação Orientada a Objetos

As principais ideias da POO utilizadas no projeto foram:

Classe: Estrutura principal representando entidades como Voluntário, ONG e Campanha.
Objeto: Instância concreta das classes (ex.: voluntário cadastrado).
Atributo: Propriedades que caracterizam as classes (nome, e-mail, CPF, status).
Método: Ações executadas pelas classes (validarEmail(), aprovarCandidato()).
Encapsulamento: Proteção dos dados e controle de acesso por meio de métodos e validações.
Mensagens: Comunicação entre objetos e módulos do sistema (envio de e-mails, respostas do sistema).
Herança: Reaproveitamento de características entre classes, como Pessoa Física e Pessoa Jurídica.
Polimorfismo: Flexibilidade para diferentes comportamentos em métodos com o mesmo nome.
Concorrência: Suporte a múltiplos usuários acessando o sistema simultaneamente.
Persistência de Estado: Manutenção das informações e status no banco de dados.

## Conclusão

Os três entregáveis — Diagrama de Classes, MER e Script do Banco de Dados — demonstram a aplicação integrada dos conceitos da Programação Orientada a Objetos e da modelagem de dados.
Essas práticas garantem que o sistema da Rede Mais Social seja modular, seguro, escalável e consistente, refletindo o alinhamento entre teoria e prática no desenvolvimento de software.