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

## Recuperar o boot do Linux - Grub

1. Com o computador desligado, insira o CD de instalação do Ubuntu na unidade e ligue a máquina.

1. Quando aparecer o menu de boot do CD, escolha a opção "Experimentar o Ubuntu";

1. Depois que o computador inicializar o Ubuntu completamente, clique em "Aplicativos > Acessórios > Terminal";

1. Quando a tela do terminal abrir, digite o seguinte código:
`sudo fdisk -l`

1. Esse comando mostrará todas as partições que existem no seu computador. Encontre a partição que contém o Ubuntu, normalmente exibida como partição "Linux";

1. Sabendo em qual a partição está o Linux, digite:
`sudo mount /dev/nomedaparticao /mnt`
Em "nomedaparticao", digite o nome da partição que está com o Linux instalado. Por exemplo:
`sudo mount /dev/sda3 /mnt`

1. Com a partição já montada, digite:
`sudo grub-install --root-directory=/mnt /dev/sda`
