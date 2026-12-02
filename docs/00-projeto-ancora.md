# Projeto-âncora: Mini-plataforma de ingressos com fila virtual

**Status:** Rascunho v0.2
**Autor:** Kevin Lopes
**Data:** 2026-12-02

## 1. Problema

Quando a venda de um evento concorrido abre, milhares de pessoas acessam ao
mesmo tempo para disputar poucos lugares. Sem controle, o sistema cai, vende o
mesmo assento para duas pessoas ou deixa lugares presos no carrinho de quem já
desistiu. Também há cobrança em duplicidade quando o usuário clica duas vezes
ou a rede reenvia a requisição. O comprador perde a confiança e o organizador
perde venda. Falta um canal que segure o pico de acesso de forma justa,
garanta um assento por pessoa e não cobre nada duas vezes.

## 2. Usuários

| Perfil | Quem é | O que precisa |
|---|---|---|
| Comprador | Pessoa que quer ir ao evento | Entrar na fila, saber sua posição, escolher assento, pagar uma única vez e receber o ingresso |
| Organizador | Produtora do evento | Cadastrar evento, setores, preços e quantidade, e definir abertura da venda e limite por pessoa |
| Operador de portaria | Equipe no dia do evento | Validar o ingresso na entrada e impedir reuso |
| Administrador da plataforma | Time técnico/negócio | Acompanhar a vazão da fila, as vendas e os incidentes durante o pico |

## 3. Funcionalidades (escopo do MVP)

1. **Cadastro de evento e inventário:** evento com data, setores, preço por setor, abertura da venda e limite de ingressos por comprador. Um mesmo evento tem os dois tipos de setor: **numerado** (assento específico, ex.: fileira C, nº 12) e **pista** (só capacidade, ex.: 5.000 lugares sem número).
2. **Fila virtual:** na abertura, os compradores entram numa fila por **ordem de chegada**, com posição e tempo estimado; o sistema libera para a área de compra **400 pessoas por minuto**.
3. **Reserva temporária:** no setor numerado, o comprador escolhe o assento; na pista, reserva uma quantidade. A reserva vale por um prazo fixo (ex.: 10 min). Se o prazo vencer ou a compra for cancelada, o assento ou a vaga volta ao estoque sozinho.
4. **Checkout com pagamento simulado e idempotente:** confirma a reserva e gera o pedido. Requisições repetidas (duplo clique, retry) não geram segunda cobrança nem segundo ingresso.
5. **Emissão e validação de ingresso:** gera um ingresso com código único (QR); a portaria valida e o código não pode ser usado duas vezes.

## 4. O que NÃO fará

- Pagamento real (gateway, cartão, Pix): o pagamento é simulado, com sucesso, falha e atraso configuráveis.
- Revenda ou transferência de ingresso entre usuários.
- Mapa de assentos gráfico elaborado: a seleção é por lista de setor/fileira/número.
- Meia-entrada, cupons, promoções ou preço dinâmico.
- Antifraude, captcha ou detecção de bots além do limite por comprador.
- Vários organizadores com isolamento (single-tenant no MVP).
- App mobile nativo e envio real de e-mail/SMS (notificação simulada).
- Reembolso e cancelamento de evento.

## 5. Por que serve como projeto de arquitetura

- **Contextos delimitados claros:** Eventos/Inventário, Fila Virtual, Reservas, Checkout/Pagamento, Ingressos.
- **Pico de carga real:** obriga a decidir como admitir tráfego (fila, rate limit, backpressure) e a medir com teste de carga.
- **Concorrência sobre recurso escasso, em duas formas:** no numerado, dois compradores disputando o mesmo assento no mesmo milissegundo; na pista, centenas decrementando o mesmo contador de capacidade sem deixá-lo negativo (lock pessimista, otimista ou reserva atômica em cache).
- **Estado com prazo:** reservas que expiram sozinhas (TTL, job de varredura ou evento agendado).
- **Idempotência e entrega pelo menos uma vez:** chave de idempotência no checkout, outbox para publicar eventos sem perder nem duplicar.
- **Eventos de domínio:** CompradorAdmitido, AssentoReservado, ReservaExpirada, PagamentoConfirmado, IngressoEmitido, IngressoValidado.
- **Saga com compensação:** pagamento falhou ou demorou além do prazo → liberar o assento.
- **Leitura x escrita desbalanceadas:** muita gente consultando a disponibilidade e pouca escrita efetiva, um bom caso para cache e CQRS.

## 6. Premissas, decisões e perguntas em aberto

**Premissas**

- Um único organizador (single-tenant) no MVP.
- O preço é fixo por setor e não muda durante a venda.
- O pagamento simulado responde em até 30 s; acima disso conta como falha.

**Decisões tomadas (2026-12-02)**

- **Meta de carga:** 40 mil compradores na fila, admissão de 400 por minuto. Com essa vazão, o último da fila espera cerca de 100 minutos, e o tempo estimado na tela precisa refletir isso.
- **Ordem da fila:** por ordem de chegada (FIFO), sem sorteio.
- **Tipos de setor:** numerado e pista juntos já no MVP.
- **Projeto-âncora:** troca do B2B de pedidos para esta plataforma registrada no [ADR-0002](adr/0002-trocar-projeto-ancora-para-plataforma-de-ingressos.md).

**Em aberto**

- Monólito modular ou serviços separados? A fila virtual é a candidata natural a componente separado por causa da escala (ADR-0003).
- Onde vive a reserva atômica (assento e contador da pista): no banco relacional (lock/constraint) ou em cache (Redis com TTL)? (ADR-0004)

## 7. Critério de "pronto" do MVP

Num teste de carga com 40 mil compradores entrando na fila na abertura, para
um evento com setores numerados e de pista e muito menos lugares que
compradores: a fila admite as pessoas por ordem de chegada a 400 por minuto,
nenhum assento numerado é vendido duas vezes, a capacidade da pista nunca é
ultrapassada, reservas vencidas voltam ao estoque, nenhum pagamento repetido
gera cobrança ou ingresso em dobro, e cada ingresso emitido é validado uma
única vez na portaria, com tudo rastreável por eventos.
