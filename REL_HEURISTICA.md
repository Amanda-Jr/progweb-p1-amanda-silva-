# Relatório de Avaliação Heurística — Projeto 1

- Autor(a): Amanda Silva
- Projeto: Catálogo de Receitas: cadastro de categorias e receitas culinárias
- O que foi avaliado: https://progweb-p1-amanda-silva-frontend.vercel.app
- Navegador: Chrome <versão>

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: __ / 100 ![Lighthouse antes](docs/s6/lighthouse-antes.png)
- Depois das correções: __ / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Teste do teclado

- Consegui cadastrar um item só com o teclado? sim
- O foco é visível? sim
- Depois de remover um item, o foco foi para: o botão "Cadastrar receita"

## Problema 1
- Onde: listas de Categorias e de Receitas (estado de erro)
- O que observei: com a API fora do ar, as duas listas mostram a mesma mensagem, "Não consegui falar com a API. Ela está rodando?". O aviso se repete, usa a palavra "API" e pergunta algo que o usuário não sabe responder; só o botão "Tentar de novo" indica o que fazer.
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 3
- Correção proposta: uma mensagem em linguagem simples ("Não foi possível carregar os dados agora. Tente novamente em instantes.") com o botão ao lado.
- Evidência: ![erro duplicado](docs/s6/p1.png)

## Problema 2
- Onde: formulários de Categoria e de Receita, com a API fora do ar
- O que observei: os formulários continuam ativos mesmo sem a lista carregada. O usuário preenche tudo e só descobre o problema ao enviar.
- Heurística violada: 5 (prevenção de erros)
- Gravidade: 2
- Correção proposta: desabilitar o botão de cadastrar enquanto a lista estiver em erro, ou avisar junto ao formulário.

## Problema 3
- Onde: botão "Tentar de novo", dentro do aviso de erro
- O que observei: o texto é vermelho, pequeno, sobre fundo rosa, e fica difícil de ler (medir a razão no DevTools).
- Heurística violada: acessibilidade (WCAG: P, perceptível)
- Gravidade: 2
- Correção proposta: vermelho mais escuro no texto e na borda (por exemplo `#842029`) ou botão preenchido.

## Problema 4
- Onde: botões "Cadastrar categoria" e "Cadastrar receita"
- O que observei: texto branco sobre o terracota `#c8553d`, com razão estimada de cerca de 4,4:1, pouco abaixo do mínimo de 4,5:1 (medir no DevTools).
- Heurística violada: acessibilidade (WCAG: P, perceptível)
- Gravidade: 2
- Correção proposta: escurecer a cor base do botão para `#a8432e`, a mesma já usada no hover.

## Problema 5
- Onde: botões "Editar" e "Remover" de cada linha das tabelas
- O que observei: cada linha repete "Editar" e "Remover" sem dizer de qual item. Quem usa leitor de tela ouve a mesma palavra várias vezes sem saber a qual receita ou categoria ela se refere.
- Heurística violada: acessibilidade (WCAG: O, operável)
- Gravidade: 2
- Correção proposta: nome completo em cada botão ("Editar Pudim de leite", "Remover categoria Massa").

## Problema 6
- Onde: caixa de confirmação ao clicar em "Remover"
- O que observei: a pergunta cita só o número ("Remover a categoria #2?"). O usuário precisa lembrar qual item tem esse número.
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 2
- Correção proposta: mostrar o nome ("Remover a categoria Massa?").

## Problema 7
- Onde: formulário de Receita, campo "Categoria"
- O que observei: sem categorias cadastradas, a lista mostra só "Selecione…" e não há aviso de que é preciso cadastrar uma categoria antes. O usuário não consegue cadastrar a receita e não sabe por quê.
- Heurística violada: 10 (ajuda e documentação)
- Gravidade: 2
- Correção proposta: com a lista de categorias vazia, mostrar ao lado do campo "Cadastre uma categoria primeiro."

## Problema 8
- Onde: primeiro acesso à página publicada
- O que observei: as listas ficam em "Carregando…" por cerca de um minuto, sem explicação. Parece que a página travou.
- Heurística violada: 1 (visibilidade do status do sistema) · específico de SPA
- Gravidade: 3
- Correção proposta: depois de alguns segundos, trocar o texto por "O servidor está iniciando, isso pode levar cerca de um minuto…".
- Evidência: ![carregando longo](docs/s6/p8.png)

## Problema 9
- Onde: depois de remover um item
- O que observei: depois de confirmar a remoção, o foco do teclado vai para o botão "Cadastrar receita", no fim da página. O item some e o usuário não é levado de volta à lista nem ao aviso de que deu certo.
- Heurística violada: acessibilidade (WCAG: O, operável) · específico de SPA
- Gravidade: 3
- Correção proposta: depois de remover ou salvar, levar o foco ao aviso de resultado (com `tabindex="-1"` e `.focus()`).
- Evidência: ![foco depois de remover](docs/s6/p9.png)

## Problema 10
- Onde: coluna "#" das duas tabelas
- O que observei: o número interno (id) aparece como primeira coluna e não significa nada para quem usa o catálogo.
- Heurística violada: 8 (design estético e minimalista)
- Gravidade: 1
- Correção proposta: remover a coluna da tela (o id continua nos botões).

## Problema 11
- Onde: tabela de Receitas
- O que observei: não há busca nem filtro por categoria. Com muitas receitas, achar uma exige rolar a lista.
- Heurística violada: 7 (flexibilidade e eficiência de uso)
- Gravidade: 1
- Correção proposta: um campo "Filtrar por categoria" acima da tabela.

## Problema 12
- Onde: botões "Editar" e "Remover" das duas tabelas
- O que observei: os dois botões são pequenos e ficam colados. "Remover" só se distingue pelo contorno vermelho.
- Heurística violada: 5 (prevenção de erros) · acessibilidade (WCAG: O, alvo de clique)
- Gravidade: 3
- Correção proposta: botões com pelo menos 24 × 24 px e espaço entre eles.
- Evidência: ![botões colados](docs/s6/p12.png)

## Problema 13
- Onde: etiqueta de categoria na tabela de Receitas ("Sobremesa", "Massa", "Salada")
- O que observei: o texto das etiquetas é minúsculo, marrom sobre amarelo claro, e difícil de ler.
- Heurística violada: acessibilidade (WCAG: P, perceptível)
- Gravidade: 2
- Correção proposta: aumentar o texto para o tamanho da tabela e escurecer a cor (por exemplo `#5a3b0c`).

## Problema 14
- Onde: cabeçalho das tabelas ("#", "NOME", "DESCRIÇÃO", "TÍTULO"…)
- O que observei: os títulos das colunas estão em cinza-marrom claro, em maiúsculas pequenas, apagados perto dos dados.
- Heurística violada: acessibilidade (WCAG: P, perceptível)
- Gravidade: 2
- Correção proposta: trocar `#8a6f5c` por um tom mais escuro, como `#5f4a3b`, e medir até passar 4,5:1.

## Problema 15
- Onde: botões "Editar" e "Remover"
- O que observei: "Editar" e "Remover" têm quase a mesma cor (terracota e vermelho) e pouco contraste, então a cor não separa a ação segura da destrutiva.
- Heurística violada: 4 (consistência e padrões)
- Gravidade: 2
- Correção proposta: "Editar" em tom neutro ou azul-escuro, "Remover" em vermelho escuro.

## Problema 16
- Onde: aviso de resultado ("Receita cadastrada.") no topo da página
- O que observei: depois de cadastrar uma receita, o aviso aparece no topo, mas o formulário de Receitas fica bem abaixo, fora da tela. Quem cadastra não vê o aviso e fica sem saber se deu certo.
- Heurística violada: 1 (visibilidade do status do sistema) · específico de SPA
- Gravidade: 3
- Correção proposta: rolar até o aviso depois da ação (`scrollIntoView`) ou exibi-lo junto ao formulário enviado.
- Evidência: ![aviso longe do formulário](docs/s6/p16.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| 9 e 16 | Foco e rolagem até o aviso depois de salvar e remover | <hash curto> |
| 4 | Cor base dos botões primários escurecida para `#a8432e` | <hash curto> |

## Resumo

- Total de problemas: 16
- De gravidade 3 ou 4: 5 (problemas 1, 8, 9, 12 e 16)
- De acessibilidade: 8 (3, 4, 5, 9, 12, 13, 14 e 15) · Específicos de SPA: 3 (8, 9 e 16)
- A navegação por teclado funciona e o foco é visível; o ponto fraco é o destino do foco depois das ações.
- Os 3 que vou resolver no Projeto 2 (protótipo da próxima semana):
  1. Problema 8: a espera longa sem explicação passa a impressão de que o sistema quebrou.
  2. Problema 16: o aviso precisa aparecer onde o usuário está olhando.
  3. Problema 9: o foco depois das ações define se dá para usar o sistema sem mouse.


## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: 95 / 100 ![Lighthouse antes](docs/s6/lighthouse-antes.png)
- Depois das correções: 100 / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| 4 | Cor base dos botões primários escurecida para `#a8432e` | <hash curto> |
| 9 (e 16) | Foco e rolagem até o aviso depois de salvar e remover | <hash curto> |