# Estrutura do acervo fotográfico

O pacote original continha 110 arquivos de imagem. A conferência por hash SHA-256 identificou que `photo-040.webp` e `photo-065.webp` eram cópias binárias idênticas. O pacote para GitHub mantém 109 fotografias distintas.

As imagens ficam em uma única localização: `public/assets/acervo/`. Essa pasta é servida diretamente pelo GitHub Pages e também copiada pelo Vite para a raiz da versão compilada. A página HTML estática aponta para `public/assets/acervo/`; a aplicação React utiliza a URL pública `/assets/acervo/`.

| Pasta | Arquivos |
|---|---:|
| `lote-01` | 20 |
| `lote-02` | 20 |
| `lote-03` | 20 |
| `lote-04` | 19 |
| `lote-05` | 20 |
| `lote-06` | 10 |

Nenhuma pasta contém 100 ou mais anexos.
