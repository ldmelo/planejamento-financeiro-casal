# Planejamento Financeiro

Aplicativo web 100% client-side — construído em HTML, CSS e JavaScript puros, sem dependências externas — para organização do orçamento mensal de casais.

## Acesso online (GitHub Pages)

O aplicativo pode ser acessado diretamente pelo navegador em:

**[https://ldmelo.github.io/planejamento-financeiro-casal/](https://ldmelo.github.io/planejamento-financeiro-casal/)**

## Funcionalidades

- **Indicadores (Mensal e Geral)**
  - Resumo de receitas, despesas e saldo do mês.
  - Divisão do consumo entre o casal (por percentual ou valores fixos em R$) com controle de gastos pessoais individuais.
  - Orçamento por categoria com opção de ocultar categorias zeradas.
  - Gráfico de evolução dos orçamentos, distribuição por categoria e projeção de parcelamentos para os próximos 6 meses.
- **Registros**
  - Lançamento e edição de receitas e despesas mensais.
  - Filtro por categoria e ordenação alfabética (A–Z) ou por valor (R$).
  - Visualização dos parcelamentos ativos no mês selecionado.
- **Parcelamentos**
  - Cadastro e controle de compras parceladas (status ativa, futura ou quitada), com cards modernos exibindo barra de progresso e valor total.
  - Adiantamento por quantidade de parcelas ou valor específico (R$), escolhendo entre encurtar o prazo ou reduzir o valor das parcelas futuras, com lançamento opcional nas despesas de um mês escolhido e opção de desfazer.
  - Cálculo automático das parcelas mensais e projeção dos próximos 6 meses.
- **Definições e Personalização**
  - Alternância entre tema claro e escuro.
  - Edição dos nomes do casal.
  - Definição de ícone personalizado (aplicado no cabeçalho, favicon e atalho de tela inicial).
  - Gerenciamento de categorias e escolha da categoria do restante do orçamento.
  - Lista de meses salvos para consulta e manutenção.
- **Privacidade e Backup**
  - Todos os dados são salvos localmente no navegador (`localStorage`, chave `pf_casal_v7`), sem envio a servidores externos.
  - Suporte a exportação e importação completa de backups em **JSON** e **CSV** (incluindo nomes, tema, ícone, categorias, meses, receitas, despesas, divisão, consumo pessoal e parcelamentos).

## Uso local

Como toda a aplicação está contida em um único arquivo estático sem dependências externas, basta abrir o arquivo [`index.html`](index.html) diretamente em qualquer navegador moderno (ou hospedá-lo em qualquer servidor estático).

## Estrutura do repositório

- `index.html` — Código completo do aplicativo (HTML, CSS e JavaScript em arquivo único).
- `README.md` — Documentação do projeto.
- `.nojekyll` — Arquivo vazio que desativa o processamento Jekyll no GitHub Pages para servir o `index.html` diretamente.
