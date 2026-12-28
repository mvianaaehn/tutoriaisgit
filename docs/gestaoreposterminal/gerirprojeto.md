
# Ciclo básico de gestão do repositório (Terminal)
---

## Breve descrição do processo de gestão do repositório

Depois de criado o repositório podemos começar a gerir o projeto. De forma resumida, isto implica um ciclo de tarefas como é mostrado no seguinte diagrama:

![Workflow simples de gestão de um projeto](./assets/imgs/gitworkflow.jpg)

Como se pode verificar, o processo começa por verificar o estado do repositório (```git status```) e, a partir das informações listadas, ativar a monitorização dos ficheiros não monitorizados e preparar as alteração a registar (```git add```). Depois, é importante registar, no Git, todas as alterações efetuadas, ou seja, tirar a "fotografia" do estado atual (```git commit```). 

Feito o registo o trabalho pode continuar, verificando-se, sistematicamente, o estado do desenvolvimento e registando-se as alterações no Git. Repete-se, assim, constantemente o ciclo de descrito.

Quando se entende que o projeto está pronto para publicação ou se pretende colocar uma cópia atualizada do repositório no GitHub efetua-se a operação *push* (```git push```).

## Passos essenciais de gestão do repositório

1. Verificar o estado no repositório:

> $ ```git status```
>
> Exemplo do resultado da execução do comando:
>
> ![Git status](./assets/imgs/gitstatus.png)
>
> Como se pode ver, existe um ficheiro monitorizado que foi modificado (1)  e uma pasta e seu conteúdo ainda por monitorizar (2).
>

2. Havendo ficheiros por monitorizar ou alterações em ficheiros já monitorizados, deve ativar-se a monitorização e preparar os ficheiros alterados para registo, através do seguinte comando:

> $ ```git add .```
>
> ou 
>
> $ ```git add "nome do ficheiro"```
>
> Onde:
>
> - ```.``` - representa todo o repositório.
>
> - ```"nome do ficheiro"``` - representa o nome de um ficheiro em concreto.

3. Após a preparação dos ficheiros para registo através do comando ```git add```, deve registar uma "fotografia" do estado atual do repositório através do seguinte comando:

> $ ```git commit -m "mensagem"```
>
> Onde: 
>
> - ```-m``` - parâmetro de especificação de mensagem a indicar.
>
> - ```"mensagem"``` - Texto da mensagem curta descritiva do commit.
>

Após o registo das alterações no Git, o processo de desenvolvimento continua, devendo-se sistematicamente efetuar esta sequência de comandos sempre que alterações relevantes no projeto acontecem.