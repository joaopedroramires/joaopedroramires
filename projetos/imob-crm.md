# IMOB CRM

Sistema de gestão comercial imobiliária para acompanhar clientes durante as etapas de atendimento, análise de crédito e venda.

## Funcionalidades

- Painel Kanban, pesquisa e filtros.
- Cadastro e acompanhamento de clientes.
- Gestão de documentos e histórico de atendimento.
- Indicadores comerciais, usuários e permissões.

## Aspectos técnicos

**Tecnologias:** PHP, SQL, JavaScript, HTML e CSS.

O desafio foi reunir os dados de cada processo comercial em uma interface que permitisse acompanhar várias negociações ao mesmo tempo. O Kanban facilita a visualização do andamento dos processos; os filtros e os detalhes de cada cliente dão acesso às informações necessárias ao atendimento.

O ambiente demonstrativo utiliza registros fictícios e alterações isoladas por sessão.

## Do quadro à ficha do cliente

Um corretor pode filtrar as negociações no Kanban, abrir a ficha de um cliente e consultar o histórico de atendimento. O gestor acompanha os indicadores da equipe no painel.

Na demonstração, o banco SQLite é recriado em memória a cada requisição. A sessão guarda as alterações do visitante entre uma página e outra. Esse desenho permite experimentar o fluxo comercial com registros fictícios sem precisar manter uma base compartilhada entre os visitantes.

[Ver imagens no portfólio](https://portfolio.ramiresweb.com.br/#projetos) · [Voltar ao perfil](../README.md)

O código-fonte e os dados de produção não são distribuídos neste repositório.

