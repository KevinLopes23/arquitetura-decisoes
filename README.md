# Arquitetura: Registro de Decisões

Repositório público onde registro as decisões de arquitetura que tomo ao longo da minha trilha rumo a arquiteto de software, usando ADRs (Architecture Decision Records).

## Projeto-âncora

Mini-plataforma de ingressos com fila virtual ([docs/00-projeto-ancora.md](docs/00-projeto-ancora.md)). As decisões registradas aqui serão, em sua maioria, sobre esse projeto.

## Stack de referência

Node/NestJS, C#/.NET, React, PostgreSQL, Docker.

## Como navegar

- Índice das decisões: [docs/adr/README.md](docs/adr/README.md)
- Template usado: [docs/adr/template.md](docs/adr/template.md)

## Convenções

- Um arquivo por decisão: `NNNN-titulo-em-kebab-case.md`
- Numeração sequencial, nunca reaproveitada
- ADRs aceitos não são apagados nem reescritos: se a decisão mudar, crio um novo ADR que substitui o anterior e atualizo o status do antigo para "Substituída por ADR NNNN"
