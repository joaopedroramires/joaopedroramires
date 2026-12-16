# ESCALA 3.0

Sistema web para gestão e automação de escalas de serviço.

## Funcionalidades

- Geração e recálculo de escalas com base na disponibilidade e no histórico.
- Gestão de afastamentos, trocas, folgas e distribuição de postos.
- Ajustes manuais e emissão de documentos.
- Gestão de usuários, permissões, planos e assinaturas.

## Aspectos técnicos

**Tecnologias:** PHP, MySQL, SQL, JavaScript, HTML e CSS.

Um dos desafios do projeto é conciliar alterações posteriores na escala com os registros existentes. A geração automática precisa respeitar afastamentos, trocas e histórico, sem impedir ajustes feitos pelos operadores.

O sistema também evoluiu para um modelo SaaS, com gerenciamento de contas e permissões em diferentes níveis.

A apresentação utiliza uma versão demonstrativa independente, com dados fictícios.

## Quando a disponibilidade muda

Imagine que uma pessoa já escalada registre um afastamento. Antes de escolher uma substituição, preciso saber quem está disponível naquele dia. Depois entram os critérios de distribuição e o histórico de serviços.

[Veja a consulta em SQLite e os três testes de datas](disponibilidade.md).

[Ver imagens no portfólio](https://portfolio.ramiresweb.com.br/#projetos) · [Voltar ao perfil](../README.md)

O código-fonte e os dados de produção não são distribuídos neste repositório.

