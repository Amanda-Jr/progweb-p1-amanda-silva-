# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Amanda Silva

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Botão de salvar | Está escrito "POST" | 2 (mundo real) | 3 |
| 2 | Campos do formulário | Os textos de exemplo são "nm_cliente", "nr_doc" e "ds_email" (nomes de coluna do banco) | 2 (mundo real) | 3 |
| 3 | Campos do formulário | Não há rótulo visível acima dos campos; só o texto de exemplo, que some quando começo a digitar | 6 (reconhecer em vez de lembrar) | 3 |
| 4 | Botão de salvar | O botão é vermelho, cor que o usuário associa a perigo ou a apagar | 4 (consistência) | 2 |
| 5 | Botão de remover (ícone "x") | O "x" para apagar é verde, sem texto, e parece um botão de confirmar | 4 (consistência) | 3 |
| 6 | Coluna de ações | A ação de editar aparece como "alt", minúsculo, abreviado e em verde claro, difícil de ler e de clicar | 2 (mundo real) | 3 |
| 7 | Títulos das seções | Aparece "REGISTRO" e "REGISTROS (GET /CLIENTES)", com verbo HTTP e rota | 2 (mundo real) | 2 |
| 8 | Cabeçalho da tabela | As colunas se chamam "id", "nm" e "doc" | 2 (mundo real) | 2 |
| 9 | Canto superior direito | Aparece "store v0.3 \| req: 17 \| env=dev \| build 2026-11", informação que só interessa a quem desenvolve | 8 (estética e minimalista) | 1 |
| 10 | Campo do documento | Não há dica do formato esperado (só números? com pontos e traço?) | 10 (ajuda e documentação) | 2 |
| 11 | Coluna "doc" | O documento aparece sem formatação (11122233344), difícil de conferir | 2 (mundo real) | 1 |
| 12 | Textos em geral | Textos de exemplo, cabeçalhos e linhas da tabela estão em cinza claro sobre fundo branco, com contraste baixo | Acessibilidade (WCAG: P, perceptível) | 3 |
| 13 | Lista de clientes | Não há busca nem filtro; com muitos clientes, achar um exige rolar a lista | 7 (flexibilidade e eficiência) | 1 |
| 14 | Botão "x" de remover | Ao clicar, o cliente some da lista na hora, sem pedir confirmação e sem como desfazer | 5 (prevenção de erros) | 4 |
| 15 | Botão de salvar | Ao clicar, o botão não muda nem trava; não aparece "Salvando…", e dá para clicar de novo e enviar duas vezes | 1 (visibilidade do status) | 3 |
| 16 | Formulário em modo de edição | Depois de clicar em "alt", não há botão para cancelar a edição; para sair, preciso recarregar a página | 3 (controle e liberdade) | 3 |
| 17 | Avisos de sucesso e erro | O aviso some rápido demais para ler, ou nem aparece; fico sem saber se a ação deu certo | 9 (reconhecer, diagnosticar e sair do erro) | 3 |
| 18 | Região dos avisos | A região onde os avisos aparecem não tem `role="status"` nem `aria-live`, então um leitor de tela não anuncia o resultado das ações | Acessibilidade (WCAG: P, perceptível) · Específico de SPA | 3 |
| 19 | Página inteira (Lighthouse) | A imagem do cabeçalho (ícone do banco) não tem texto alternativo; um leitor de tela não sabe o que ela é | Acessibilidade (WCAG: P, perceptível) | 2 |
| 20 | Aba do navegador (Lighthouse) | A página não tem `<title>`; a aba não mostra o nome do sistema e um leitor de tela não anuncia onde o usuário está | Acessibilidade (WCAG: P, perceptível) | 3 |
| 21 | Zoom da página (Lighthouse) | A página bloqueia o zoom (`user-scalable="no"`); quem tem baixa visão não consegue ampliar o texto | Acessibilidade (WCAG: P, perceptível) | 3 |
| 22 | Estrutura da página (Lighthouse) | A página não tem região principal (`<main>`); quem navega por leitor de tela não consegue pular direto para o conteúdo | Acessibilidade (WCAG: O, operável) | 2 |
| 23 | Página inteira (Lighthouse) | A página não declara o idioma (`lang` no `<html>`); um leitor de tela pode ler os textos em português com a pronúncia errada | Acessibilidade (WCAG: P, perceptível) | 3 |
| 24 | Títulos da página (Lighthouse) | Os títulos pulam de nível; a hierarquia não segue a ordem (`h1` → `h2` → `h3`), o que atrapalha quem navega por títulos | Acessibilidade (WCAG: O, operável) | 2 |
| 25 | Cabeçalho e linhas da tabela (Lighthouse) | Os títulos das colunas e os dados dos clientes estão em cinza claro sobre fundo branco, com pouco contraste | Acessibilidade (WCAG: P, perceptível) | 3 |
| 26 | Ação "alt" da tabela (Lighthouse) | O texto "alt" está em verde claro sobre fundo branco e quase não se lê | Acessibilidade (WCAG: P, perceptível) | 3 |
| 27 | Faixa do topo (Lighthouse) | O texto "store v0.3 \| req: 17 \| env=dev \| build 2026-11" está em cinza claro sobre fundo azul-acinzentado e quase não se lê | Acessibilidade (WCAG: P, perceptível) | 1 |
| 28 | Textos de exemplo dos campos (Lighthouse) | Os textos "nm_cliente", "nr_doc" e "ds_email" estão em cinza muito claro sobre fundo branco e quase não se leem | Acessibilidade (WCAG: P, perceptível) | 3 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 93
- Depois do Passo A7: 100
- Depois do Passo A8: 100

## Teste do teclado

- Antes: consegui cadastrar um cliente só com o teclado? não
- Depois: consegui cadastrar um cliente só com o teclado? sim