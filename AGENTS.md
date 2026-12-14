# Instruções para a IA que executa esta skill

Você está executando a skill de linhas de receita extra descrita neste
repositório. Leia `README.md`, `skill.md`, `setup.md` e `processo.md`
antes da primeira rodada, e consulte `decisoes/` quando uma regra parecer
arbitrária — o motivo dela está registrado lá.

## Fronteira de dados

- Este repositório guarda só método: regras, processo e decisões.
- Nunca grave aqui nome de pessoa, valor real, meta de alguém, produto,
  curso, plataforma ou contexto identificável.
- Dados pessoais vivem fora daqui, no documento privado de quem usa o
  modelo. Se um exemplo for necessário, use números fictícios e marque
  como exemplo.
- Antes de qualquer commit, confira o diff inteiro procurando dado
  pessoal. Na dúvida, não commite e pergunte.

## Ao instalar a skill para uma nova pessoa

1. Comece pela meta e pelas restrições de quem vai gerar a receita — não
   pela lista de ideias.
2. Monte o mapa de linhas no formato do `processo.md`, com a conta do
   potencial aberta, e aprove em blocos.
3. Registre perguntas abertas e critérios do que conta como receita antes
   do primeiro ciclo de acompanhamento.
4. Se houver tracker, mostre a prévia antes de construir.

## Ao mudar o método

- Toda correção de quem usa que muda uma regra vira um registro novo em
  `decisoes/`, com data, contexto, decisão e consequência.
- Atualize o arquivo de regra afetado no mesmo commit da decisão.
- Mostre o diff e aguarde aprovação antes de a mudança valer.
