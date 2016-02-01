### Listar
- método: GET
- uri: /usuario/
- token: não

### Adicionar
- método: POST
- uri: /usuario/
- token: sim
- parâmetros
  - nome (string)
  - email (string)
  - password (string)
  - localidade (objeto)
    - uf (string)
    - estado (string)
    - cidade (string)

### Atualizar
- método: PUT
- uri: /usuario/{id}
- token: sim
- parâmetros
  - nome (string)
  - email (string)
  - password (string)
  - localidade (objeto)
    - uf (string)
    - estado (string)
    - cidade (string)

### Apagar
- método: DELETE
- uri : /usuario/{id}
- token: sim