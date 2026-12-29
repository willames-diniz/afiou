<p align="center"><img src="imagens/icone.png" width="88" alt="Ícone do Afiou"></p>

<h1 align="center">Afiou</h1>

<p align="center">
  Sistema de agendamento e gestão para barbearias.<br>
  <strong><a href="https://www.afiou.app.br">www.afiou.app.br</a></strong>
</p>

> Este repositório é uma **apresentação do projeto**. O código do produto é privado, e posso mostrá-lo em entrevista.

## O problema

Em barbearia pequena, quem corta o cabelo também responde mensagem, anota horário e fecha o caixa.
O Afiou deixa o cliente marcar sozinho por um link e coloca agenda, clientes e financeiro no celular do dono.

## Telas

<table>
  <tr>
    <td width="25%"><img src="imagens/agendamento.png" alt="Página em que o cliente escolhe serviço, barbeiro e horário"></td>
    <td width="25%"><img src="imagens/inicio.png" alt="Início do painel, com faturamento do dia e próximo cliente"></td>
    <td width="25%"><img src="imagens/agenda.png" alt="Agenda do dia com dois barbeiros lado a lado"></td>
    <td width="25%"><img src="imagens/configuracao.png" alt="Configuração guiada dos serviços e preços"></td>
  </tr>
  <tr>
    <td align="center">Agendamento do cliente</td>
    <td align="center">Início do dono</td>
    <td align="center">Agenda da equipe</td>
    <td align="center">Configuração guiada</td>
  </tr>
</table>

<sub>Telas com dados fictícios.</sub>

## O que o sistema faz

- **Cliente:** marca pelo link da barbearia, sem criar conta, em etapas que aparecem uma de cada vez.
- **Dono:** agenda em grade, bloqueio de horários, clientes, financeiro, relatórios e lembretes prontos para o WhatsApp.
- **Barbeiro:** painel próprio, para ver, marcar e concluir só os seus atendimentos.
- **Assinatura:** teste grátis e cobrança mensal integrada.

## Tecnologias

| Parte | Ferramentas |
|---|---|
| Interface | Next.js (App Router), React, TypeScript, Tailwind CSS |
| Dados e acesso | Supabase, PostgreSQL, login com Google |
| Validação e testes | Zod, Vitest e testes em SQL |
| Cobrança | Asaas, com webhook |
| Hospedagem | Vercel |

```mermaid
flowchart LR
  C[Cliente] --> A[Aplicação Next.js]
  D[Dono] --> A
  B[Barbeiro] --> A
  A --> P[(PostgreSQL<br>regras de acesso por linha)]
  S[Cobrança] -- webhook --> A
```

## Decisões que mais importaram

**1. Uma barbearia nunca enxerga os dados da outra.**
Várias empresas usam o mesmo banco. Em vez de confiar só na tela ou no servidor, a separação fica no próprio
PostgreSQL, com Row Level Security. Se uma consulta esquecer um filtro, o banco ainda recusa.

**2. Dois clientes não ocupam o mesmo horário.**
Conferir se o horário está livre e depois gravar deixa uma brecha entre os dois passos. Uma restrição no banco recusa
horários que se cruzam, mesmo com dois pedidos no mesmo instante.

**3. Cada pessoa recebe só o que precisa.**
O barbeiro trabalha apenas na própria agenda, e só vê o telefone de quem ele já atendeu.

**4. Marcar tem que ser rápido.**
Barbearia sem recepcionista não para o corte para digitar telefone. No painel, basta o nome, e o sistema sugere quem já
tem cadastro.

## Qualidade

- **552** testes automatizados na aplicação.
- **772** verificações no banco, incluindo tentativas de acessar dados de outra barbearia.
- **32** migrações versionadas, com as decisões técnicas documentadas.

<sub>Números de dezembro de 2026.</sub>

## Como foi feito

Projeto próprio, da ideia à publicação, desenvolvido com apoio de IA (Claude Code).

## Direitos

© 2026 Willames Diniz. Todos os direitos reservados. Este repositório não tem licença de código aberto: textos, imagens,
ícones e marca não podem ser copiados nem reutilizados sem autorização. Veja [LICENSE](LICENSE).
