# Requisitos do Sistema - FichaTech

## 1. Objetivo

Definir os requisitos iniciais do FichaTech, um sistema web destinado ao gerenciamento de ingredientes, elaboração de fichas técnicas e cálculo de custos de produção na gastronomia.

## 2. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | O sistema deverá permitir cadastrar ingredientes. |
| RF02 | O sistema deverá permitir consultar, editar e excluir ingredientes cadastrados. |
| RF03 | O sistema deverá armazenar informações como nome, especificação, marca, categoria de medida, quantidade da embalagem, unidade de compra e preço de compra dos ingredientes. |
| RF04 | O sistema deverá permitir cadastrar fichas técnicas. |
| RF05 | O sistema deverá permitir consultar, editar e excluir fichas técnicas. |
| RF06 | O sistema deverá permitir adicionar ingredientes e suas respectivas quantidades às receitas. |
| RF07 | O sistema deverá permitir cadastrar novos ingredientes durante a elaboração de uma receita, sem que o usuário precise abandonar a tela de cadastro. |
| RF08 | O sistema deverá verificar a existência de ingredientes com nomes equivalentes antes de permitir um novo cadastro. |
| RF09 | Quando encontrar um ingrediente já cadastrado, o sistema deverá oferecer a opção de utilizá-lo. |
| RF10 | O sistema deverá calcular automaticamente o custo dos ingredientes utilizados em cada receita. |
| RF11 | O sistema deverá apresentar o custo total de produção de cada receita. |
| RF12 | O sistema deverá calcular o custo por porção, considerando o rendimento informado na ficha técnica. |
| RF13 | Após o cadastro de um novo ingrediente durante a elaboração de uma receita, o sistema deverá selecioná-lo automaticamente na ficha técnica. |
| RF14 | O sistema deverá permitir utilizar unidades de medida compatíveis entre a compra do ingrediente e sua utilização na receita. |

## 3. Requisitos não funcionais

- **RNF01:** O sistema deverá possuir uma interface intuitiva e de fácil utilização.
- **RNF02:** A aplicação deverá ser acessível por navegadores web.
- **RNF03:** O sistema deverá utilizar um banco de dados relacional para armazenar as informações.
- **RNF04:** Os dados numéricos utilizados nos cálculos deverão preservar a precisão decimal.
- **RNF05:** O sistema deverá validar os dados informados pelos usuários.
- **RNF06:** O código deverá ser organizado em camadas, facilitando a manutenção e a evolução da aplicação.
- **RNF07:** O sistema deverá garantir a integridade dos relacionamentos entre ingredientes, fichas técnicas e seus respectivos componentes.

## 4. Regras de negócio

- **RN01:** O preço de compra de um ingrediente deverá ser maior que zero.
- **RN02:** A quantidade da embalagem de um ingrediente deverá ser maior que zero.
- **RN03:** A quantidade utilizada de um ingrediente em uma receita deverá ser maior que zero.
- **RN04:** O rendimento de uma receita deverá ser maior que zero.
- **RN05:** Uma receita deverá possuir pelo menos um ingrediente para que seu custo seja calculado.
- **RN06:** O custo de cada ingrediente utilizado deverá ser proporcional à quantidade informada na receita.
- **RN07:** O custo total da receita deverá corresponder à soma dos custos de todos os ingredientes utilizados.
- **RN08:** O custo por porção deverá ser calculado dividindo o custo total da receita pelo seu rendimento.
- **RN09:** A comparação de nomes deverá desconsiderar diferenças entre letras maiúsculas e minúsculas e espaços desnecessários.
- **RN10:** Quando um ingrediente equivalente já estiver cadastrado, o sistema deverá oferecer sua seleção em vez de criar automaticamente outro registro.
- **RN11:** Ingredientes com especificações diferentes poderão possuir cadastros separados, mesmo que seus nomes sejam semelhantes.
- **RN12:** As conversões automáticas de unidades deverão ocorrer somente entre unidades da mesma categoria: massa, volume ou unidade.
- **RN13:** As unidades de massa deverão permitir conversões entre mg, g e kg. As unidades de volume deverão permitir conversões entre ml e L.
- **RN14:** O custo do ingrediente utilizado na receita deverá ser calculado proporcionalmente à quantidade utilizada em relação à quantidade da embalagem.
- **RN15:** A quantidade utilizada na receita deverá ser convertida para uma unidade compatível com a unidade de compra antes do cálculo do custo.
- **RN16:** Alterações no preço de compra de um ingrediente deverão refletir nos custos atuais de todas as receitas que o utilizam.

## 5. Escopo inicial

A primeira versão do FichaTech terá como foco o gerenciamento de ingredientes, a elaboração de fichas técnicas e o cálculo dos custos diretos dos ingredientes.

O sistema deverá permitir o cadastro de ingredientes com diferentes quantidades de embalagem, como 500 g, 2 kg, 200 ml, 1,5 L e embalagens com múltiplas unidades.

Funcionalidades relacionadas à mão de obra, custos indiretos, despesas operacionais e formação de preços de venda serão consideradas em etapas futuras do desenvolvimento.

## 6. Funcionalidades futuras

- Histórico de alterações dos preços dos ingredientes.
- Relatórios de evolução dos custos de ingredientes e receitas.
- Gerenciamento de mão de obra e custos indiretos.
- Formação de preços de venda.
- Controle de estoque e movimentações.
- Indicadores de desempenho, incluindo CMV, quando houver dados suficientes para calculá-lo.

## 7. Status

Documento inicial de requisitos, sujeito a revisões durante o desenvolvimento do projeto.
