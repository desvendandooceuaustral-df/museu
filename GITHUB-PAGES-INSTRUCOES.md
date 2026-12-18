# Como colocar o Museu DCA no GitHub Pages

## Opção recomendada: GitHub Desktop

1. Instale e abra o GitHub Desktop.
2. Use **File → Clone repository** para baixar o repositório do Museu DCA.
3. Extraia `Museu-DCA-GitHub-pronto.zip` no computador.
4. Abra a pasta extraída. Selecione tudo que está dentro dela (`index.html`, `assets`, `public`, `src`, `package.json`, favicons, `README.md` e demais arquivos) e copie para a pasta local clonada do repositório.
5. Aceite substituir os arquivos de mesmo nome. Não apague a pasta `.git` do repositório local.
6. Volte ao GitHub Desktop. Confira as alterações, escreva uma mensagem de commit e clique em **Commit to main**.
7. Clique em **Push origin** para enviar as alterações ao GitHub.
8. No site do GitHub, acesse o repositório → **Settings → Pages**. Selecione **Deploy from a branch**, branch `main` e pasta `/(root)`. Salve.
9. Aguarde a publicação aparecer na área **Pages** das configurações e abra o endereço informado pelo GitHub.

## Pela interface do site do GitHub

1. Abra o repositório e entre na aba **Code**.
2. Clique em **Add file → Upload files**.
3. Extraia o ZIP primeiro; não envie o ZIP como se fosse o site.
4. Envie os arquivos e pastas do conteúdo extraído para a raiz do repositório. Se a interface não aceitar a pasta inteira, use o GitHub Desktop, que preserva a estrutura de pastas com mais facilidade.
5. Confirme em **Commit changes**.
6. Ative o GitHub Pages em **Settings → Pages**, usando `main` e `/(root)`.

## Como conferir se a cópia está no lugar certo

Na raiz do repositório, o arquivo `index.html` deve aparecer no mesmo nível de `assets/`, `public/` e `favicon.png`. Não deve existir apenas `Museu-DCA-main/index.html`, pois essa pasta extra pode impedir o GitHub Pages de encontrar a página inicial.

O `index.html` é a versão estática pronta para GitHub Pages. O código React/TanStack está incluído para desenvolvimento, mas o GitHub Pages não inicia um servidor Node automaticamente.
