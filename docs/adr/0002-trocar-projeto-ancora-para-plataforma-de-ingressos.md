# 0002. Trocar o projeto-âncora para uma plataforma de ingressos com fila virtual

- **Status:** Aceita
- **Data:** 2026-12-02
- **Decisores:** Kevin Lopes

## Contexto

O ADR-0001 foi escrito tendo como projeto-âncora uma mini-plataforma B2B de pedidos (catálogo, pedidos, estoque e faturamento). O projeto-âncora é o sistema sobre o qual vou tomar e registrar a maior parte das decisões da trilha, então ele precisa forçar decisões arquiteturais difíceis, e não só modelagem de negócio.

O B2B de pedidos exercita contextos delimitados e consistência entre pedido e estoque, mas o volume é baixo e previsível: poucos compradores, pouca disputa pelo mesmo item. Muitas decisões ficariam no papel, sem um cenário que obrigue a medir.

## Alternativas consideradas

- **Manter o B2B de pedidos:** domínio já descrito e próximo do trabalho do dia a dia, mas pouca pressão de carga e concorrência.
- **Carteira de pontos de fidelidade (ledger):** ótimo para event sourcing, CQRS e consistência forte; pouco pico de carga.
- **Helpdesk com SLA:** bom para timers longos, máquina de estados e multi-tenant; desafio de escala moderado.
- **Agendamento de oficina de frota:** saga e alocação de recurso escasso; domínio familiar, carga baixa.
- **Plataforma de feature flags:** leitura em altíssima escala e plano de controle x dados; domínio mais abstrato para mostrar em portfólio.
- **Plataforma de ingressos com fila virtual:** pico de carga real, disputa pelo mesmo assento, reservas com prazo, idempotência de pagamento e saga com compensação, tudo num domínio que qualquer pessoa entende.

## Decisão

Vamos usar como projeto-âncora uma mini-plataforma de ingressos com fila virtual, descrita em [docs/00-projeto-ancora.md](../00-projeto-ancora.md). O B2B de pedidos deixa de ser o projeto-âncora.

O ADR-0001 não é alterado: a menção ao B2B lá descreve o contexto da data em que foi escrito, e a decisão dele (usar ADRs) continua valendo.

## Consequências

- **Positivas:** o critério de pronto passa a ser medido (teste de carga com 40 mil na fila e 400 admitidos por minuto); decisões como reserva atômica, fila e idempotência têm cenário concreto para serem provadas; o projeto é fácil de explicar em entrevista.
- **Negativas / trade-offs:** o domínio é mais distante do meu trabalho diário; exige montar teste de carga e simulador de pagamento, que não entregam funcionalidade ao usuário.
- **Riscos e como mitigar:** escopo crescer (revenda, meia-entrada, mapa gráfico). Mitigo com a lista "O que NÃO fará" do documento do projeto, que só muda por novo ADR.

## Referências

- [docs/00-projeto-ancora.md](../00-projeto-ancora.md)
- [ADR-0001: Usar ADRs para registrar decisões](0001-usar-adrs-para-registrar-decisoes.md)
