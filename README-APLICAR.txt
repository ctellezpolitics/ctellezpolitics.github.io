ATUALIZAÇÃO DO SITE — SOBRE E CONTATO (TRÊS IDIOMAS)

1. Faça uma cópia de segurança da pasta atual do projeto.
2. Extraia o conteúdo deste ZIP diretamente na raiz de:
   C:\Users\Erica\Sites\claudiotellez
3. Aceite a substituição dos arquivos existentes.
4. No PowerShell, execute:

   cd "$HOME\Sites\claudiotellez"
   hugo --minify
   hugo server

5. Confira:
   http://localhost:1313/about/
   http://localhost:1313/pt-br/about/
   http://localhost:1313/es/about/
   http://localhost:1313/contact/
   http://localhost:1313/pt-br/contact/
   http://localhost:1313/es/contact/

6. Se estiver tudo correto, pare o servidor com Ctrl+C e execute:

   git add .
   git status
   git commit -m "Update about pages and add multilingual contact form"
   git push

FORMULÁRIO:
- O formulário utiliza FormSubmit (https://formsubmit.co/), serviço gratuito de encaminhamento de formulários.
- Na primeira submissão real, FormSubmit enviará um e-mail de ativação para tellez.ca@gmail.com.
- É necessário abrir esse e-mail e confirmar/ativar o formulário. Até essa confirmação, as mensagens não serão encaminhadas.
- Depois de ativado, as mensagens serão encaminhadas para tellez.ca@gmail.com.
- O formulário envia nome, e-mail, assunto e mensagem ao FormSubmit, que processa os dados para encaminhar o e-mail. A página informa isso ao visitante.
