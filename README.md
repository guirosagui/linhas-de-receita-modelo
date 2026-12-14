# Skill de Linhas de Receita Extra

Skill para uma IA ajudar uma pessoa ou família a mapear, priorizar e
acompanhar linhas de receita extra: de onde pode vir dinheiro novo, quanto
cada linha pode trazer, o que ela custa em tempo e o que precisa ser
decidido para ela sair do papel. Este repositório guarda apenas método —
nenhum dado pessoal, nome, valor real ou contexto de ninguém. Os dados
vivem fora daqui, no documento privado de quem usa a skill.

A skill é o pacote transferível. O agente é a IA que a executa com a
memória daquela pessoa, acesso ao documento compartilhado, ferramentas,
rotina de checagem e um nível de autonomia combinado.

## Como funciona

1. **Meta explícita primeiro.** Antes de listar ideias, define-se quanto
   se quer gerar por mês e por quê — por exemplo, repor uma renda que
   acabou, cobrir uma parcela nova ou construir uma reserva. Sem meta,
   toda ideia parece boa e nenhuma vira prioridade.
2. **Uma seção por linha de receita.** Atendimentos, produtos digitais ou
   cursos, aulas, projetos pontuais, redução de custo fixo via
   enquadramento tributário — cada linha ganha potencial, prós, contras,
   status, próximo passo e decisão pendente, no mesmo formato, para dar
   para comparar.
3. **Documento compartilhado como caixa postal.** Quando mais de uma
   pessoa (e mais de uma IA) participa, o plano mora num documento que
   todos leem e editam de forma assíncrona, com registro datado e autor.
   Ninguém precisa estar online ao mesmo tempo.
4. **Acompanhamento contra a meta.** Um tracker leve registra o que entrou
   por linha, com o mínimo de atrito para quem registra, e mostra o
   avanço contra a meta mensal. O que conta como receita é definido antes
   de começar a contar.
5. Cada decisão que muda o método vira um registro em `decisoes/`.

## Como começar

Entregue este repositório à sua IA de preferência e cole este prompt:

> Quero adotar a skill de linhas de receita extra deste repositório:
> https://github.com/guirosagui/linhas-de-receita-modelo
>
> Leia estes documentos antes de começar (versão web, legível online):
> - Visão geral: https://guirosagui.github.io/linhas-de-receita-modelo/
> - README: https://guirosagui.github.io/linhas-de-receita-modelo/README.html
> - AGENTS.md: https://guirosagui.github.io/linhas-de-receita-modelo/AGENTS.html
> - skill.md: https://guirosagui.github.io/linhas-de-receita-modelo/skill.html
> - setup.md: https://guirosagui.github.io/linhas-de-receita-modelo/setup.html
> - processo.md: https://guirosagui.github.io/linhas-de-receita-modelo/processo.html
>
> Depois conduza o setup comigo, passo a passo: qual é a minha meta
> mensal e por quê, quais linhas de receita fazem sentido para a minha
> realidade e quais perguntas estão abertas. Não presuma nada sobre mim —
> pergunte. Começamos no nível de autonomia acompanhado: você propõe, eu
> aprovo.

## Arquivos

- [`processo.md`](processo.md) — o processo completo: meta, mapa de
  linhas, documento compartilhado, tracker, critérios do que conta como
  receita e autonomia graduada
- [`skill.md`](skill.md) — o que é a skill, como ela se diferencia do
  agente que a executa e o que falta para outra pessoa adotar
- [`setup.md`](setup.md) — guia de instalação: meta, inventário de
  possibilidades, documento compartilhado, perguntas abertas e primeiro
  ciclo de acompanhamento
- [`AGENTS.md`](AGENTS.md) — instruções para a IA que for executar a skill
