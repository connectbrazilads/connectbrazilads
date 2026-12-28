<p align="center">
  <img src="assets/banner.png" alt="Diego Cabral: Engenharia Full-Stack e IA em produção. Porto Alegre, remoto." width="100%">
</p>

Mais de 9 anos em operações técnicas e digitais. Hoje desenvolvo **sistemas, integrações e IA**: mapeio o gargalo da operação, conecto sistemas antigos e APIs, subo o backend e entrego a tela que a equipe usa todos os dias.

🟢 **Aberto a vagas PJ ou CLT (remoto) e a projetos.**

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-diegocabral.netlify.app-d8a839?style=for-the-badge&labelColor=1a1c1f)](https://diegocabral.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Falar_sobre_vaga-d8a839?style=for-the-badge&labelColor=1a1c1f)](https://www.linkedin.com/in/diegocabral-tech/)
[![E-mail](https://img.shields.io/badge/E--mail-Tenho_um_projeto-d8a839?style=for-the-badge&labelColor=1a1c1f)](mailto:diegocardosocabral@gmail.com)

| +400 | +1.200 | 7 → até 3 dias |
|:---:|:---:|:---:|
| clientes ativos na operação LCD Digital | impressoras online no parque | fechamento mensal com o LCD Digital Web |

## Sistemas que construo e evoluo

O código é privado porque envolve dados de clientes. Aqui está o que cada sistema faz.

<table>
<tr>
<td width="50%" valign="top">

### iLux Flow
**Atendimento, CRM e IA**

<img src="assets/iluxflow.png" alt="Painel do iLux Flow com dados de demonstração" width="100%">

WhatsApp, CRM, ordens de serviço e cobrança numa só tela, com dados vindos de um ERP Firebird.

**10 empresas · 80 atendentes · +20 WhatsApps**

`React` `Node.js` `Prisma` `PostgreSQL` `Gemini`

</td>
<td width="50%" valign="top">

### iLux Billing
**Bilhetagem de impressão**

<img src="assets/iluxbilling.png" alt="Parque de impressoras no iLux Billing com dados de demonstração" width="100%">

Coleta contadores das impressoras, avisa sobre toner e fecha a cobrança da locação.

**5 empresas em homologação · 1.262 testes de backend** · [vitrine](https://iluxbilling.com.br)

`Python` `FastAPI` `PostgreSQL` `Next.js`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LCD Digital Web
**Modernização de sistema legado**

Sucessor web de um ERP Firebird: contratos, faturas, boletos/Pix e NFS-e.

**~500 boletos por mês**

`Next.js` `Fastify` `Prisma` `PostgreSQL` `Docker`

</td>
<td width="50%" valign="top">

### BellaPro Agenda · RevGuard AI
**Produtos próprios**

SaaS de agendamento com CRM, cobrança recorrente e IA no WhatsApp. [Ver BellaPro](https://bellaproagenda.com.br)

RevGuard AI: análise de perdas de receita em operações B2B.

`React` `Node.js` `Fastify` `Gemini`

</td>
</tr>
</table>

<sub>As telas mostram dados de demonstração.</sub>

## Problemas difíceis que resolvi

<details>
<summary><b>O WhatsApp reenvia o mesmo aviso</b> (iLux Flow)</summary>

**Problema:** sem proteção, a mensagem é processada duas vezes e o cliente pode receber resposta repetida.

**Solução:** cada mensagem é reservada pelo par empresa + ID externo antes de ser processada (em memória, por 5 minutos). Se o processamento falha, a reserva é liberada para o próximo reenvio, e o erro de uma mensagem não derruba o resto do lote.

</details>

<details>
<summary><b>A internet do cliente cai e a leitura não pode se perder</b> (iLux Billing)</summary>

**Problema:** a leitura do contador alimenta a cobrança, então não pode sumir nem ser contada duas vezes no reenvio.

**Solução:** o agente guarda a leitura num banco local (SQLite), com ID próprio e o horário real da coleta, e reenvia quando a API volta. A API tem índice único por empresa e ID, e leituras atrasadas entram só no histórico.

</details>

<details>
<summary><b>O mesmo pagamento chega por dois caminhos</b> (LCD Digital Web)</summary>

**Problema:** o aviso do banco e a consulta periódica podem trazer o mesmo pagamento. Lançar duas vezes estraga o financeiro.

**Solução:** cada lançamento recebe uma chave única e previsível, ligada ao boleto e ao dia do pagamento, e a baixa atualiza boleto, fatura e contas a receber numa única transação.

</details>

## Stack

| Área | Ferramentas |
|---|---|
| Front-end | TypeScript, React, Next.js, Tailwind CSS |
| Back-end | Node.js (Fastify, Express), Python (FastAPI), APIs REST, webhooks |
| Dados | PostgreSQL, Prisma, SQLAlchemy, integração com Firebird |
| IA e automação | Gemini API, OpenAI API, tool-calling, n8n |
| Infra | Docker, Traefik, EasyPanel, VPS |
