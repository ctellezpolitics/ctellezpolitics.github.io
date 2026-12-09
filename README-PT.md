# Claudio Téllez — Hugo starter

Este pacote contém a primeira estrutura do site autoral em Hugo, com três áreas editoriais independentes:

- Português: `content/pt-br/`
- English: `content/en/`
- Español: `content/es/`

## Como instalar no projeto local

1. Extraia o conteúdo deste ZIP diretamente na pasta `C:\Users\Erica\Sites\claudiotellez`.
2. Quando o Windows perguntar, permita substituir o `hugo.toml` existente.
3. Abra o PowerShell 7 e execute:

```powershell
cd "$HOME\Sites\claudiotellez"
hugo server
```

4. Abra o endereço local indicado pelo Hugo, normalmente `http://localhost:1313/`.

## Estrutura principal

- `hugo.toml`: configuração multilíngue.
- `layouts/`: templates HTML próprios.
- `static/css/site.css`: identidade visual editorial escura.
- `i18n/`: rótulos traduzidos da interface.
- `content/`: páginas e publicações nos três idiomas.
- `.gitignore`: evita enviar os arquivos gerados para o GitHub.

## Publicar um artigo

Crie um arquivo Markdown na pasta de posts do idioma correspondente. Exemplo: `content/pt-br/posts/ensaio-exemplo.md`.

```toml
+++
title = "Título do ensaio"
date = 2026-12-08
description = "Uma descrição breve do texto."
category = "Teoria Política"
+++

Comece o texto aqui.
```

Para artigos em inglês, use `content/en/posts/`. Para espanhol, `content/es/posts/`.

## Working Papers

Crie cada ficha em `content/pt-br/working-papers/`, por exemplo:

```toml
+++
title = "Título do working paper"
date = 2026-12-08
year = 2026
description = "Resumo breve."
pdf_url = "https://zenodo.org/records/SEU-REGISTRO/files/paper.pdf"
doi = "SEU-DOI"
+++

Resumo e informações adicionais do trabalho.
```

Use o link real do Zenodo quando o documento estiver publicado. Não deixe os valores de exemplo no site público.

## Observação

O pacote ainda não ativa o GitHub Pages. Primeiro vamos validar o site localmente; em seguida criaremos o workflow de publicação e configuraremos o GitHub Pages para usar GitHub Actions.
