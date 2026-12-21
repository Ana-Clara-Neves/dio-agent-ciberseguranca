# DIO Agent — Especialização em Cibersegurança

Este repositório apresenta a evolução do **DIO Agent** para atuar como **mentor de cibersegurança**, capaz de analisar vulnerabilidades em código e infraestrutura com foco defensivo, fazendo perguntas de contexto e classificando riscos antes de orientar a correção.

## Por que escolhi esta especialização?
Para transformar um agente genérico numa ferramenta educativa de AppSec que ensina a pensar em **impacto, probabilidade e severidade** em vez de apenas entregar respostas prontas.

## Arquivos criados e alterados
- `skills/vulnerability-analysis/SKILL.md`: roteiro defensivo da nova skill.
- `skills/vulnerability-analysis/README.md`: explicação da skill para humanos.
- `agent/knowledge/security-basics.md`: base de conhecimento (vulnerabilidade, ameaça, risco, tríade CID e boas práticas).
- `agent/persona.md`: adaptação da persona para atuar como mentor de segurança.
- `AGENTS.md`: registo da skill `vulnerability-analysis` na tabela de skills.
- `app.py`: código de laboratório demonstrando SQL Injection e a correção com consulta parametrizada.

## Como executar no Hermes
1. Clone este repositório e abra o terminal do VS Code na pasta raiz do projeto.
2. Execute o `hermes` a partir da raiz do projeto (para que ele encontre os ficheiros de `agent/` e `skills/`).
3. Teste pedindo uma análise de segurança do `app.py` ou descrevendo um cenário de servidor Ubuntu de laboratório exposto à internet.

## Melhoria escolhida
Padronização da saída de análise com **Impacto, Probabilidade e Severidade** em todos os casos, permitindo comparar diferentes vulnerabilidades de forma consistente.
