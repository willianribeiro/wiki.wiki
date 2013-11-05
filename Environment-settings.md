## Git + Github

1. Verificar se existe chave ssh
`ls ~/.ssh`

1. Se não gerar a ssh
`ssh-keygen -t rsa -C "comment" `(ex.: comment = github)

1. Copiar a ssh
`sudo apt-get install xclip`
`cat ~/.ssh/id-rsa.pub | xclip -sel clip`

1. Adicionar a ssh no github
`Accounts Settings > ssh keys > add ssh key`

1. Verificar se há conexão com o github
`ssh git@github.com`

1. Alterar nome e e-mail
`git config --global user.name "Your Name"` e
`git config --global user.email "Your E-mail"`

1. Inicializar um repositório git. No diretório local do projeto executar o comando:
`git init`

1. Clonar repositório
`git clone <ssh do repositório>`

***
