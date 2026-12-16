# TAF — Gestão de avaliações físicas

Aplicação web para organizar avaliações, registrar resultados e emitir documentos.

## Funcionalidades

- Criação de avaliações por chamada ou seleção personalizada.
- Busca de participantes e lançamento de resultados em lote.
- Classificação automática a partir dos índices de referência.
- Consulta dos critérios de avaliação.
- Exportação de documentos em Word e PDF.

## Aspectos técnicos

**Tecnologias:** PHP, SQL, JavaScript, AJAX, HTML e CSS.

O desafio técnico é manter a classificação coerente entre a interface, o armazenamento dos resultados e os relatórios. A aplicação também permite consultar os critérios usados no cálculo.

A versão demonstrativa contém dados fictícios e não depende do ambiente institucional original.

## Como tratar uma prova que não se aplica

A sustentação aparece na tabela de referência. Na versão demonstrativa, a tela de lançamento mostra “Não aplicável” e o cálculo da menção final desconsidera essa prova. Registrar zero nesse campo mudaria o significado do resultado.

A suíte de testes dos índices verificou **1.379 classificações nos limites das faixas**. Esses casos ajudam a identificar quando uma marca exata, no ponto de mudança entre duas menções, cai na faixa errada.

[Ver imagens no portfólio](https://portfolio.ramiresweb.com.br/#projetos) · [Voltar ao perfil](../README.md)

O código-fonte e os dados de produção não são distribuídos neste repositório.

