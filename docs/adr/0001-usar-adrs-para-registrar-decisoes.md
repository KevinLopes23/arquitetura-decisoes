# 0001. Usar ADRs para registrar decisões

- **Status:** Aceita
- **Data:** 2026-12-02
- **Decisores:** Kevin Lopes

## Contexto

Estou em uma trilha de 16 meses para me tornar arquiteto de software, desenvolvendo uma mini-plataforma B2B de pedidos como projeto-âncora. Ao longo do caminho vou tomar muitas decisões técnicas (estilo de arquitetura, banco de dados, comunicação entre serviços, autenticação, estratégia de deploy etc.).

Sem registro, o raciocínio por trás de cada escolha se perde: meses depois não lembro por que decidi algo, não consigo avaliar se a decisão ainda faz sentido e não tenho evidência do meu processo de pensamento para mostrar em entrevistas ou no portfólio.

## Alternativas consideradas

- **Não registrar nada:** zero esforço, mas perde-se o contexto e o histórico.
- **Wiki ou documento único (Notion, Google Docs):** fácil de editar, mas o histórico de mudanças é fraco, as decisões se misturam e o material fica longe do código.
- **Comentários e README no código:** próximos do código, mas não capturam alternativas descartadas nem o contexto da época.
- **ADRs em Markdown versionados no Git:** um arquivo por decisão, histórico via Git, público e revisável.

## Decisão

Vou registrar decisões arquiteturais relevantes como ADRs em Markdown, neste repositório público, em `docs/adr/`, usando o template em `docs/adr/template.md`.

Regras:

1. Um ADR por decisão, numerado sequencialmente (`NNNN-titulo-em-kebab-case.md`).
2. Um ADR aceito não é reescrito. Se a decisão mudar, crio um novo ADR e marco o anterior como "Substituída por ADR NNNN".
3. Registro uma decisão quando ela for difícil de reverter, afetar mais de um componente ou tiver alternativas razoáveis que valha a pena documentar.
4. O índice em `docs/adr/README.md` é atualizado a cada novo ADR.

## Consequências

- **Positivas:** histórico rastreável do raciocínio; treino em explicitar trade-offs; material público de portfólio; hábito que se transfere para o trabalho.
- **Negativas / trade-offs:** custo de tempo para escrever; risco de burocracia se eu registrar decisões triviais.
- **Riscos e mitigação:** abandonar o hábito. Mitigo com um ADR curto por decisão relevante e revisão semanal na trilha.

## Referências

- Michael Nygard, "Documenting Architecture Decisions" (post que popularizou o formato)
- https://adr.github.io/
- https://github.com/architecture-decision-record/architecture-decision-record
- https://github.com/adr/madr
