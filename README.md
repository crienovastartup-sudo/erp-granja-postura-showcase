# ERP para Granja de Postura Comercial

> **Vitrine.** O código-fonte deste sistema é privado. Este repositório mostra o que o sistema faz.
> Projeto sob gestão de [David Araújo](https://www.linkedin.com/in/davidjaraujo) · INTERA Technology

![Visão geral](screenshots/02-visao-geral.png)

## O problema

Granjas de postura costumam controlar produção, vendas, fábrica de ração, frota e fiscal em planilhas e sistemas separados. Isso esconde o custo real por ave e por ovo e atrasa as decisões.

## A solução

Um ERP único, multiempresa e multifilial, que liga a produção no galpão ao faturamento, ao fiscal e ao resultado (DRE).

## Funcionalidades

**Produção avícola**
- Lotes de aves por galpão, postura, quebra e mortalidade por período
- Curva de postura real comparada ao padrão da linhagem, com alerta de queda
- Vacinação por lote, ambiência dos galpões e relação água:ração
- Classificação de ovos por calibre, com margem por calibre
- Rastreabilidade do ovo até o galpão e o lote de origem
- Bem-estar animal, inspeção sanitária e controle de pragas
- Monitoramento IoT dos galpões
- Alerta de lotes próximos da validade

**Comercial e logística**
- Vendas com carrinho, comissão por vendedor e gerente, e status do pedido até o faturamento
- Força de vendas no celular e Portal do Cliente B2B com login separado
- Rotas de entrega com mapa, trânsito ao vivo, modo motorista e monitor da frota
- Endereçamento de estoque (WMS leve), lista de separação FEFO e etiquetas
- Frota: documentos, vencimentos e histórico de manutenção

**Fiscal, financeiro e gestão**
- NF-e e DANFE em PDF, SPED fiscal e contábil, CFOP automático (homologação)
- Contas a pagar e receber, plano de contas e DRE automática
- Relatório gerencial com EBITDA, ROI, payback, comparativo entre filiais e previsão de caixa
- Fábrica de ração, compras, almoxarifado e imobilizado
- RH e folha de pagamento, CRM, contratos de fornecimento, tarefas, chamados, central de ajuda e mensagens internas
- Segurança patrimonial e controle de visitantes
- Ranking de vendedores, produtos e clientes no painel inicial

**Segurança**
- Login com sessão por token, permissões por módulo e por filial
- Validação no servidor, limite de requisições e log de auditoria de cada alteração
- Cabeçalhos de segurança HTTP

## Tecnologias

React · Vite · JavaScript · Cloudflare Workers · API própria · jsPDF · Leaflet · OSRM · TomTom Traffic

## Telas

| Abertura | Alerta de validade | Ranking comercial |
| --- | --- | --- |
| ![](screenshots/01-carregando.png) | ![](screenshots/03-alerta-validade.png) | ![](screenshots/04-ranking.png) |

**Módulos**

![Módulos do sistema](screenshots/05-modulos.png)

*Telas com dados fictícios de demonstração. Nomes de pessoas, clientes e da empresa ocultados.*

## Demonstração

Demonstração com dados fictícios disponível sob solicitação pelo [LinkedIn](https://www.linkedin.com/in/davidjaraujo).

---

**English:** A multi-company ERP for commercial egg farms: flock and laying-rate tracking, egg grading and traceability, sales and B2B customer portal, delivery routing with live traffic, light WMS, e-invoicing (Brazil), P&L, management reports and audit logging. Source code is private; demo available on request.
