# Endpoints da EcoManage API 

## Endpoints de Fornecedores 
### Requer que o usuário esteja autenticado.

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
### Endpoints públicos (Não necessitam de autenticação).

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

## Endpoint de Produções
### Requer que o usuário esteja autenticado.

**1. Listar Todas Produções (Obtem todas produções cadastradas)**
```http
GET /v1/productions
```

**2. Cadastrar Nova Produção (Cadastra uma nova produção)**
```http
POST /v1/productions
```

**3. Obter uma Produção (Obtem uma produção pelo ID)**
```http
GET /v1/productions/{id}
```

**4. Obter uma Produção (Obtem uma produção pelo Number)**
```http
GET /v1/productions/{number}
```

**5. Atualizar Status Para Cultivo (Atualiza o status de uma produção em plantio)**
```http
PUT /v1/productions/{id}/to-cultivation
```

**6. Atualizar Status Para Colheita (Atualiza o status de uma produção em cultivo)**
```http
PUT /v1/productions/{id}/to-harvest
```

**7. Finalizar Produção (Atualiza o status de uma produção para finalizada)**
```http
PUT /v1/productions/{id}/finish
```

**8. Cancelar Produção (Atualiza o status de uma produção para cancelada)**
```http
PUT /v1/productions/{id}/cancel
```



