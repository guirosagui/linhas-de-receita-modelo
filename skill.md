# A skill de linhas de receita extra

Este repositório guarda uma **skill**: o pacote transferível de método,
regras, processo e setup que ensina uma IA a ajudar uma pessoa ou família
a mapear linhas de receita extra, priorizar entre elas e acompanhar o
avanço contra uma meta mensal explícita.

A skill, sozinha, não é um agente. O **agente** é a IA que a executa
quando junta quatro coisas: as instruções daqui, acesso às ferramentas de
quem usa, a memória privada daquela pessoa e um nível de autonomia
combinado. Quando duas pessoas participam — por exemplo, um casal em que
uma é a dona das linhas e a outra ajuda a acompanhar — pode haver dois
agentes, um de cada pessoa, conversando por um documento compartilhado.

## Os sete passos, e onde esta skill está

1. **Definir o trabalho** — mapear, priorizar e acompanhar linhas de
   receita; não vender, não cobrar e não movimentar dinheiro por ninguém.
   Feito: é o escopo descrito no README e no `processo.md`.
2. **Escrever as instruções** — processo, critérios e decisões em texto
   que qualquer IA lê. Feito: `processo.md`, `setup.md`, `AGENTS.md`.
3. **Dar as mãos** — conectar o documento compartilhado e, se houver, o
   tracker de registro. Funciona para quem criou a skill; o caminho para
   outra pessoa montar o seu é o [`setup.md`](setup.md).
4. **Separar a memória privada** — meta, linhas reais, valores e decisões
   fora das instruções, no documento privado de quem usa. Feito por
   desenho; o setup define o que essa memória precisa conter.
5. **Calibrar a autonomia** — começar acompanhado, com proposta e
   aprovação, e subir de nível com a confiança. Feito: parâmetro
   registrado no `processo.md`.
6. **Criar o ciclo de aprendizado** — cada correção vira regra registrada.
   Feito: é o papel de `decisoes/`.
7. **Agendar a rotina** — checagem periódica do documento compartilhado,
   reportando só o que mudou, e revisão do avanço contra a meta. Funciona
   para quem criou a skill; a receita para outra pessoa agendar na IA dela
   entra no guia de instalação.

## O que falta para outra pessoa adotar

- Um documento-modelo vazio, com a estrutura de seções pronta para copiar.
- Testes com outras IAs e com uma segunda pessoa ou família, para
  descobrir onde as instruções pressupõem o contexto de quem criou a
  skill.
- Uma licença para o repositório público.

Enquanto isso não existe, a skill já opera para quem a criou. O
repositório é a parte transferível. Meta, linhas reais e confiança
calibrada cada pessoa constrói as suas, com a IA que escolher.
