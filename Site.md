### Visualizando dados do site atual
- método: GET
- uri: /
- token: não

### Cadastrar Site
- método: POST
- uri: /site/
- token: sim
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
- token: sim

### Atualizando Site
- método: PUT
- uri: /site/{id}
- token: sim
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
- token: sim