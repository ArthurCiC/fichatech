# Modelagem do Banco de Dados - FichaTech

## 1. Objetivo

Documentar a estrutura inicial do banco de dados do FichaTech, identificando suas entidades, atributos e relacionamentos.

## 2. Entidades

### 2.1 Ingredient (Ingrediente)

Representa os ingredientes cadastrados no sistema, armazenando suas informações de identificação, compra e medida.

| Atributo | Descrição |
|---|---|
| id | Identificador único do ingrediente. |
| name | Nome do ingrediente. |
| specification | Especificação ou característica do ingrediente. |
| brand | Marca do ingrediente. |
| measurementCategory | Categoria de medida: massa, volume ou unidade. |
| packageQuantity | Quantidade contida na embalagem. |
| purchaseUnit | Unidade de medida utilizada na compra. |
| purchasePrice | Preço de compra da embalagem. |

### 2.2 Recipe (Ficha técnica)

Representa as fichas técnicas cadastradas no sistema, contendo informações sobre as preparações.

| Atributo | Descrição |
|---|---|
| id | Identificador único da ficha técnica. |
| name | Nome da preparação. |
| description | Descrição da preparação. |
| yieldQuantity | Quantidade produzida pela receita. |
| yieldUnit | Unidade de medida do rendimento. |

### 2.3 RecipeIngredient (Ingrediente da receita)

Representa a associação entre um ingrediente e uma ficha técnica, armazenando a quantidade utilizada de cada ingrediente na preparação.

| Atributo | Descrição |
|---|---|
| id | Identificador único do registro. |
| recipeId | Referência à ficha técnica. |
| ingredientId | Referência ao ingrediente cadastrado. |
| quantity | Quantidade do ingrediente utilizada na receita. |
| unit | Unidade de medida utilizada na receita. |

## 3. Relacionamentos

- Uma ficha técnica poderá possuir vários ingredientes.
- Um ingrediente poderá ser utilizado em várias fichas técnicas.
- A entidade RecipeIngredient será responsável por representar o relacionamento entre Recipe e Ingredient.
- Cada registro de RecipeIngredient deverá estar associado a uma única ficha técnica e a um único ingrediente.

## 4. Observações

- Os valores monetários e as quantidades deverão utilizar tipos numéricos com precisão decimal.
- As unidades de medida deverão respeitar suas respectivas categorias.
- As conversões automáticas serão permitidas somente entre unidades da mesma categoria.
- Os custos das receitas serão calculados com base nos preços atuais dos ingredientes cadastrados.

## 5. Status

Modelagem inicial, sujeita a revisões durante o desenvolvimento do projeto.
