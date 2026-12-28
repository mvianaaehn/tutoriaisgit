# Inicializar um repositorio local (Terminal)

## Definição de repositório

Um repositório no *Git* pode ser definido como um espaço onde ficam guardados os ficheiros de um projeto e todo o histórico das suas alterações ao longo do tempo. Na prática, corresponde à pasta do projeto, que incorpora uma subpasta oculta como nome ***.git***, que contém a base de dados do controlo de versões onde constam *commits*, *ramos*, *etiquetas* e *metadados*.

Os repositórios podem ser de dois tipos:

- **Repositório local**: corresponde a um repositório alojado num computador pessoal sendo a sua gestão efetuada localmente sem recurso a uma rede ou servidor.
- **Repositório remoto**: corresponde a uma cópia de um repositório local alojada num servidor ou plataforma como, por exemplo, GitHub, GitLab ou Bitbucket.

## Processo de criação de um repositório local

Para criar um repositório local executa as seguintes tarefas, executando os correspondentes comandos no terminal:

1. Criar a pasta do repositório:

> ```mkdir "caminho/pasta"```

Onde:

- ```"caminho/pasta"```- correspnde à localização (caminho) e o nome da pasta.

2. Aceder à pasta através do seguinte comando:

> ```cd caminho/pasta```

3. Incialializar um novo repositório Git:

> ```git init```
>
>> Este comando permite criar uma pasta oculta intitulada ***.git*** onde é gerido todo o repositório, registando todo o histórico de desenvolvimento do projeto.
>>
>> ***Nota bem***: esta pasta não de ser removida ou alterada de forma manual, sob pena de se perder toda a informação da gestão do reposotório.
>

4. Incializado o repositório podemos ver o seu estado através do seguinte comando:

> ```git status```
>
>> Este comando permite obter várias informações, nomeadamente:
>> - O branch atual;
>> - O estado do *commits*;
>> - O estado do ficheiros do projeto. Podem assumir os seguintes valores:
>>   - ***untracked*** - ficheiro(s) ignorado(s), isto é, ainda não controlado(s) pelo Git;
>>   - ***tracked*** - ficheiro(s) controlado(s) e monitorizado(s) pelo Git;
>>   - ***commited*** - ficheiro(s) e respetivo histórico guardado(s) pelo Git;
>> - As tarefas pendentes.   

[Índice](../readme.md)