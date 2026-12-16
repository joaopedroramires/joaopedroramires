# Quem pode assumir o turno de 16 de dezembro?

Este exercício usa SQLite e quatro pessoas fictícias. Escrevi uma versão simplificada da regra de disponibilidade para mostrar como testar as datas de início e fim de um afastamento. O exemplo é independente do código do ESCALA.

Considerei um turno por dia. O afastamento inclui o primeiro e o último dia. Quem já está na agenda daquele dia também fica de fora.

```sql
WITH
  equipe(id, nome) AS (
    VALUES (1, 'Ana'), (2, 'Bia'), (3, 'Caio'), (4, 'Davi')
  ),
  afastamento(pessoa, inicio, fim) AS (
    VALUES (1, '2026-12-14', '2026-12-16'),
           (2, '2026-12-16', '2026-12-18'),
           (3, '2026-12-12', '2026-12-15')
  ),
  agenda(pessoa, dia) AS (
    VALUES (4, '2026-12-16')
  ),
  turno(dia) AS (VALUES ('2026-12-16'))
SELECT e.nome
FROM equipe AS e CROSS JOIN turno AS t
WHERE NOT EXISTS (
  SELECT 1 FROM afastamento AS a
  WHERE a.pessoa = e.id AND t.dia BETWEEN a.inicio AND a.fim
)
AND NOT EXISTS (
  SELECT 1 FROM agenda AS g
  WHERE g.pessoa = e.id AND g.dia = t.dia
)
ORDER BY e.nome;
```

**Resultado esperado em 16/12/2026 — Caio.** O afastamento de Ana termina nesse dia, o de Bia começa e Davi já está escalado. Caio voltou a ficar disponível depois do dia 15.

## Como conferir os limites

Execute a consulta no SQLite. Para repetir os testes, altere apenas a data em `turno(dia)`. Mantenha o compromisso de Davi no dia 16.

| Data do turno | Pessoas disponíveis |
| --- | --- |
| 2026-12-15 | Bia e Davi |
| 2026-12-16 | Caio |
| 2026-12-17 | Ana, Caio e Davi |

Cada `NOT EXISTS` descarta a pessoa assim que há um registro impeditivo. Mesmo com dois afastamentos sobrepostos, a consulta continua avaliando uma única linha por pessoa. A distribuição dos postos e o equilíbrio entre participantes ficam para uma etapa posterior.

[Conheça o ESCALA](escala.md) · [Voltar ao perfil](../README.md)
