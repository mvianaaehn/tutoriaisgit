# Monitorizar o histórico de *commits* (Terminal)

O Git permite aceder com facilidade ao histórico de *commits* através do seguinte comando:

> $ ```git log```
>
> O exemplo a seguir representa um trecho do resultado do comando:
>
> ![Git log](./assets/imgs/gitlog.png)
>
> Como se pode verificar, é apresentado a lista dos *commits* realizados. Na descrição de cada commit constam as seguintes informações:
>
> 1. O código hash identificativo do *commit*;
>  
> 2. A data e hora da execução do *commit*;
>
> 3. A mensagem associada ao *commit*;
>
> 4. O autor (nome e email) do *commit*
>

Podemos, também, obter o histórico de *commits* em formato reduzido com o seguinte comando:
>
> $ ```git log --oneline```
>
> O resultado a apresentação da lista de *commits* em formato reduzido, onde consta o código hash abreviado do commite e a mensagem associada:
>
> ![git log abreviado](./assets/imgs/gitlogonline.png)
