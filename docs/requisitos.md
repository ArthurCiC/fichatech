# Requisitos do Sistema - FichaTech

## 1. Objetivo

Definir os requisitos iniciais do FichaTech, um sistema web destinado ao gerenciamento de ingredientes, elaboração de fichas técnicas e cálculo de custos de produção na gastronomia.

## 2. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | O sistema deverá permitir cadastrar ingredientes. |
| RF02 | O sistema deverá permitir consultar, editar e excluir ingredientes cadastrados. |
| RF03 | O sistema deverá armazenar informações como nome, unidade de medida, quantidade da embalagem e preço de compra dos ingredientes. |
| RF04 | O sistema deverá permitir cadastrar fichas técnicas. |
| RF05 | O sistema deverá permitir consultar, editar e excluir fichas técnicas. |
| RF06 | O sistema deverá permitir adicionar ingredientes e suas respectivas quantidades às receitas. |
| RF07 | O sistema deverá calcular automaticamente o custo dos ingredientes utilizados em cada receita. |
| RF08 | O sistema deverá apresentar o custo total de produção de cada receita. |
| RF09 | O sistema deverá calcular o custo por porção, considerando o rendimento informado na ficha técnica. |

## 3. Requisitos não funcionais

- **RNF01:** O sistema deverá possuir uma interface intuitiva e de fácil utilização.
- **RNF02:** A aplicação deverá ser acessível por navegadores web.
- **RNF03:** O sistema deverá utilizar um banco de dados relacional para armazenar as informações.
- **RNF04:** Os dados numéricos utilizados nos cálculos deverão preservar a precisão decimal.
- **RNF05:** O sistema deverá validar os dados informados pelos usuários.
- **RNF06:** O código deverá ser organizado em camadas, facilitando a manutenção e a evolução da aplicação.

## 4. Regras de negócio

- **RN01:** O preço de compra de um ingrediente deverá ser maior que zero.
- **RN02:** A quantidade da embalagem de um ingrediente deverá ser maior que zero.
- **RN03:** A quantidade utilizada de um ingrediente em uma receita deverá ser maior que zero.
- **RN04:** O rendimento de uma receita deverá ser maior que zero.
- **RN05:** Uma receita deverá possuir pelo menos um ingrediente para que seu custo seja calculado.
- **RN06:** O custo de cada ingrediente utilizado deverá ser proporcional à quantidade informada na receita.
- **RN07:** O custo total da receita deverá corresponder à soma dos custos de todos os ingredientes utilizados.
- **RN08:** O custo por porção deverá ser calculado dividindo o custo total da receita pelo seu rendimento.

## 5. Escopo inicial

A primeira versão do FichaTech terá como foco o gerenciamento de ingredientes, a elaboração de fichas técnicas e o cálculo dos custos diretos dos ingredientes.

Funcionalidades relacionadas à mão de obra, custos indiretos, despesas operacionais e formação de preços de venda serão consideradas em etapas futuras do desenvolvimento.

## 6. Status

Documento inicial de requisitos, sujeito a revisões durante o desenvolvimento do projeto.
