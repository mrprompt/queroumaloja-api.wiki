### Listar
- método: GET
- uri: /usuario/

### Adicionar
- método: POST
- uri: /usuario/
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