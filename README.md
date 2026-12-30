# NovaPay — Reembolsos Parciais com Testes Primeiro e Idempotência na AWS conduzidos com Agentes de IA

**Papel:** Software Engineer (Dev & QA) · **Contexto:** projeto prático baseado em um cenário real de fintech,
plataforma de pagamentos implantada na minha própria conta AWS · **Stack:** Python · AWS Lambda · API Gateway ·
DynamoDB · pytest · Claude Code · Git/GitHub

![Arquitetura da solução](architecture.png)

## O problema
Um ticket de produto pedia reembolsos parciais: um lojista queria devolver parte de um pagamento, não o pedido inteiro.
A plataforma só sabia devolver tudo. A liderança de engenharia acrescentou a regra que mais importa em pagamentos: um
clique duplo, uma nova tentativa ou uma rede lenta nunca podem reembolsar duas vezes.

## O que eu fiz (dirigindo um time de agentes de IA)
- Salvei o ticket junto do código (`specs/refunds-ticket.md`) e pedi ao agente `qa-engineer` que transformasse o
  ticket em checagens "pronto quando" verificáveis, em centavos inteiros.
- Coloquei as regras do time no `CLAUDE.md`: um ticket vai para `specs/` antes de qualquer código; todo reembolso leva
  um request id; o mesmo request id nunca reembolsa duas vezes.
- Pedi ao agente `qa-engineer` os testes que falham primeiro: um reembolso parcial, um reembolso maior do que o que
  sobra, e o mesmo pedido enviado duas vezes.
- Pedi ao agente `backend-developer` que construísse até os testes passarem, sem mudar os testes.
- Pedi a um agente `code-reviewer` separado que conferisse a regra do dinheiro, depois revisei e fiz o merge do pull
  request eu mesmo.
- Transformei todo o jeito de trabalhar numa skill reutilizável do Claude Code, a `/ticket-to-pr`.
- A minha parte, com as minhas palavras: [como você leu os planos, o que conferiu no código, o que pediu para os agentes
  mudarem].

## Resultados
- **Testes primeiro:** 4 falhando antes da mudança, **12 passed** depois, sem nenhum teste alterado.
- **Idempotência:** cada reembolso só é salvo se o request id dele for novo (uma escrita condicional no DynamoDB,
  `attribute_not_exists(id)`): um clique duplo reembolsa **uma vez**.
- **Regra do dinheiro mantida:** todo valor em centavos inteiros, nenhum float; um reembolso maior do que o que sobra é
  recusado.
- **Validado de ponta a ponta no deploy no ar:** $3.00 reembolsados de um pagamento de $10.59, **$7.59 restantes**, um
  reembolso só depois de um clique duplo.
- **Entregue com revisão:** o veredito de um agente revisor independente, um pull request com a descrição em palavras
  simples, merge feito.
- **Repetível:** o procedimento salvo como skill (ticket → spec → testes primeiro → código → verde → revisão → pull
  request).

## A escrita idempotente
~~~python
[cole aqui o seu put_new ou as linhas do reembolso]
~~~

## Evidências
| O que mostra | Print |
|---|---|
| O ticket e as checagens "pronto quando", marcadas | ![spec](01-pronto-quando.png) |
| Os quatro testes novos falhando primeiro | ![vermelho](02-testes-vermelhos.png) |
| Todos os testes passando depois da mudança | ![verde](03-testes-verdes.png) |
| Um clique duplo que reembolsa uma vez | ![clique duplo](04-clique-duplo.png) |
| O app no ar depois do deploy: $7.59 restantes | ![no ar](05-reembolso-no-ar.png) |
| O pull request com merge e a skill | ![pr](06-pr-e-skill.png) |

## Como funciona
1. Salvar o ticket e transformar em checagens "pronto quando".
2. Escrever primeiro os testes que falham.
3. Mudar o código até todos os testes passarem; cada reembolso só é salvo se o request id for novo.
4. Testar numa cópia local, fazer o deploy, conferir no ar, passar pela revisão, fazer o merge.
5. Transformar o procedimento numa skill que o agente segue do mesmo jeito na próxima vez.

## O que eu aprendi
  - **Ticket e checagens "pronto quando":** escrever as checagens antes do código, com números exatos em centavos (1059 − 300 =
  759), definiu o que era "pronto" antes de começar. Só marquei `[x]` com uma prova escrita: um *****, a revisão ou o app no ar.
  Duas checagens não tinham prova nenhuma, então escrevi os *****s que faltavam e mostrei que eles falhavam no código antigo.
  - **Idempotência e clique duplo:** a forma certa de impedir um reembolso duplo não é desativar o botão, é dar a cada pedido um
  `request_id` e deixar o banco garantir a regra. O reembolso só é gravado se aquele id ainda não existe, e o valor só é somado se
  não passar do que foi pago. Com isso, dois cliques, um reenvio pela rede ou dois pedidos ao mesmo tempo dão um reembolso só, e os
  *****s com duas threads começando juntas provam isso.
  - **Transformar um jeito de trabalhar numa skill:** depois de levar a #112 do ticket até o merge, escrevi os passos numa skill
  (`ticket-to-pr`): quem faz cada um (qa-engineer, backend-developer, code-reviewer), as regras que nunca mudam e as checagens antes
  de dizer "pronto". Ao rodar a skill no próprio ticket, ela achou o que eu tinha pulado: o veredito da revisão no PR e as provas
  das checagens. Uma skill boa também serve para conferir o trabalho, não só para repetir.

---
[Marques Polastri] · [https://www.linkedin.com/in/marquespolastri/]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
