### Visualizando dados do site atual
- método: GET
- uri: /

### Cadastrar Site
- método: POST
- uri: /site/
- parâmetros:
  - nome (string)
  - dominio (string)
  - emails (array)
  - enderecos (array)
  - telefones (array)
  - categorias (array)

### Visualizando Site
- método: GET
- uri: /site/{id}

### Atualizando Site
- método: PUT
- uri: /site/{id}
- parâmetros:
  - nome (string)
  - dominio (string)
  - emails (array)
  - enderecos (array)
  - telefones (array)
  - categorias (array)

### Removendo Site
- método: DELETE
- uri: /site/{id}