# Configurações globais importantes do Git (Via terminal)

Existem duas configurações globais iniciais que devem ser realizadas logo após a instalação do Git: a definição do nome e do email do utilizador. Este último deve ser o mail associado ao GitHub, de forma a integrar os repositórios nesta plataforma.

## Configuração do nome do utilizador

1.	Abrir terminal em modo Git Bash;

2.	Digitar e executar o comando Git para configurar o nome do utilizador:

> ```git config --global user.name “nome do utilizador"```

Onde:

> ```“nome do utilizador”``` – substituir pelo nome do utilizador

## Configuração do mail do utilizador para gestão de versões

3.	Ainda no terminal, digitar e executar o comando Git para configurar globalmente o email do utilizador:

> ```git config --global user.email “mail@user.dom”```

Onde:

```“mail@user.dom”``` – substituir pelo email utilizado para gerir os repositórios. normalmente utiliza-se o email do utilizador gerado pelo GitHub ([ver como obter](../instalacoes/mailgerado.md)). 

## Verificar as configurações globais definidas

4.	Digitar e executar no terminal o seguinte comando Git para visualizar todas as configurações definidas:

> ```git config --list```

5.	Pode-se obter uma configuração específica indicando-a no comando Git, da seguinte forma:

> ```git config --get elem.config```

Onde:

```elem.config``` – substituir pela configuração específica, por exemplo, user.name ou user.email. 

## Outras configurações com relevância

6. Definição global do nome por defeito do branch principal:

>```git config --global init.defaultBranch main```

Onde:

```main``` - é o nome por defeito do branch principal. Nas versões mais recentes do Git, ```main```é o nome assumido por defeito na instalação.  

7. Definição global do editor por defeito do Git:

> ```git config --global core.editor "nome do editor"```

Onde:

```"nome do editor``` - substituir pelo nome do editor. Pode assumir, por exemplo, os valores de ```"code --wait"```, ```"subl -n -w"```, ```"vim"```, ```"nano"``` para ***Visual Studio Code***, ***Sublime Text***, ***Vim*** e ***Nano***, respetivamente.

[Índice](../readme.md)