# Museu de Ciências Desvendando o Céu Austral

Projeto do site institucional do Museu, com uma página HTML pronta para publicação no GitHub Pages e o código-fonte React/TanStack para desenvolvimento.

## Publicar rapidamente no GitHub Pages

Este pacote já contém um `index.html` independente na raiz. Para publicar a versão estática pelo GitHub Pages, **não envie o arquivo ZIP ao repositório**: primeiro extraia o ZIP no computador e envie o conteúdo extraído.

1. Extraia o ZIP. Abra a pasta extraída e confirme que `index.html`, `assets/`, `public/` e `favicon.png` aparecem diretamente nela.
2. Abra o repositório no GitHub Desktop (ou clone o repositório para o computador).
3. Copie todos os itens de dentro da pasta extraída para a pasta local do repositório, substituindo os arquivos antigos quando solicitado. Não copie a pasta externa inteira como uma subpasta `Museu-DCA-main`.
4. No GitHub Desktop, escreva uma mensagem como `Atualiza site do Museu DCA`, clique em **Commit to main** e depois em **Push origin**.
5. No GitHub, abra **Settings → Pages**. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e a pasta `/(root)`, e salve.

O GitHub Pages encontrará o `index.html` na raiz. As imagens da galeria ficam em `public/assets/acervo/`; a versão estática já aponta para esse caminho.

## Executar a aplicação React/TanStack

O código-fonte React está preservado em `src/`. Requer Node.js e as dependências do `package.json`. Na raiz do projeto, execute:

```bash
npm install
npm run dev
```

Para compilar:

```bash
npm run build
```

O GitHub Pages não executa um servidor Node/TanStack Start. Para publicar a aplicação React/TanStack, é necessário um ambiente de hospedagem compatível com a saída de produção ou configurar uma exportação estática apropriada. Para o fluxo simples indicado acima, use o `index.html` pronto.

## Calendário de visitação 2027

O calendário está na página **Visitação**, em visualização mensal individual, com navegação entre meses, mês inicial automático, legenda inferior explicativa, descrições de eventos e feriados, links Google Agenda e downloads `.ics`. O arquivo anual está em `public/assets/calendario-museu-dca-2027.ics`. Os pontos facultativos específicos do TRF5 não são apresentados como feriados gerais; eventos cuja edição de 2027 depende de divulgação anual estão identificados como pendentes de confirmação.

## Acervo fotográfico

O pacote contém 109 fotografias distintas em WebP, organizadas em seis lotes dentro de `public/assets/acervo/`. Cada lote tem no máximo 20 arquivos. A antiga duplicação entre `assets/acervo/`, `public/assets/acervo/` e aliases legados foi removida. A fotografia repetida `photo-065.webp` foi eliminada; a referência correspondente da galeria também foi retirada.

## Documentação

- `GITHUB-PAGES-INSTRUCOES.md`: instruções de publicação com GitHub Desktop e pela interface web.
- `docs/ESTRUTURA-DO-ACERVO.md`: organização das fotografias.
- `docs/ACERVO-FOTOGRAFICO.md`: relação do acervo e legendas.
- `docs/RESPONSIVE-TESTS.md`: testes responsivos.
- `docs/LINKS-AUDIT.md`: auditoria dos links externos.
