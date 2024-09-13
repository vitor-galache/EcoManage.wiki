# Endpoints da API 

## Endpoint de Fornecedores

**1. Listar Fornecedores (Obtem todos fornecedores cadastrados)**

```http
GET /v1/suppliers
```
**2. Cadastrar Fornecedor (Cadastra um novo fornecedor)**
```http
POST /v1/suppliers
```
**3. Obter Fornecedor (Obtem um fornecedor pelo ID)**
```http
GET /v1/suppliers/{id}
```
**4. Atualizar Fornecedor (Atualiza os registros de um fornecedor já cadastrado)**
```http
PUT /v1/suppliers/{id}
```
**5. Excluir Fornecedor (Excluí um fornecedor cadastrado)**
```http
DELETE /v1/suppliers/{id}
```

## Endpoint de Produtos

**1. Listar Produtos Ativos (Obtem todos produtos ativos)**

```http
GET /v1/products
```
**2. Cadastrar Produtos (Cadastra um novo produto)**
```http
POST /v1/products
```
**3. Obter Produto (Obtem um produto pelo ID)**
```http
GET /v1/products/{id}
```
**4. Obter Produto (Obtem um produto pelo Slug)**
```http
GET /v1/products/{slug}
```

**5. Atualizar Produto (Atualiza as informações de um produto cadastrado)**
```http
PUT /v1/products/{id}
```
**6. Inativar Produto (Inativa um produto cadastrado)**
```http
PUT /v1/products/{id}
```


