## Erro após fazer a importação do template no Overleaf
Após a importação do template no Overleaf, você irá se deparar com o seguinte erro em seu projeto.

![error-wrong-main](https://github.com/Renato2012/uecetex2/assets/9983708/aa4f76cb-a125-4442-a8c9-75a793dee822)

## Por que esse erro acontece?
O erro ocorre porque o Overleaf seleciona o arquivo principal errado.

## Quando esse erro acontece?
Esse erro ocorre em dois casos:
1. Logo após importar o template ueceTeX2.
2. Quando você tentar Compilar o projeto com o arquivo preambulo.tex selecionado.

# Como resolver esse erro?
### Primeiro caso (após importação):
Você deve selecionar o arquivo principal (main) correto.
1. Clique em **Menu** (canto esquerdo superior);

![menu](https://github.com/Renato2012/uecetex2/assets/9983708/b113cda9-face-4221-9785-6b08c91a053b)

2. Em Documento principal, selecione o **documento.tex**

![main-documento tex](https://github.com/Renato2012/uecetex2/assets/9983708/2067c669-7939-438c-9743-f5efcadfb533)

Apenas isso é suficiente, saia do Menu (clique fora da região) e clique em **Recompilar**.


***

### Segundo caso (arquivo preambulo.tex selecionado)
Mesmo após o passo anterior, o seu projeto ainda pode apresentar erro de compilação.
Isso acontecerá sempre que você selecionar o arquivo **preambulo.tex**, e tentar Compilar o projeto com esse arquivo selecionado.
(Selecionado aqui, se refere ao fato do nome do arquivo ficar destacado em verde).

![preambulo tex](https://github.com/Renato2012/uecetex2/assets/9983708/b9c1e35c-af6d-4ea1-bfe1-d8b4c010d6bd)

Para solucionar esse problema, basta clicar sobre o arquivo **documento.tex** e clicar em Recompilar.

![documento tex](https://github.com/Renato2012/uecetex2/assets/9983708/6c01e78d-6471-495f-9a60-23149f0ede6c)

Isso é suficiente.