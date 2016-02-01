### Listar
- método: GET
- uri: /parceiro/
- token: não

### Cadastrar
- método: POST
- uri: /parceiro/
- token: sim
- parâmetros:
  - nome (string)
  - atuacao (string)
  - url (string)
  - imagem (objeto)

### Atualizar
- método: PUT
- uri: /parceiro/{id}
- token: sim
- parâmetros:
  - nome (string)
  - atuacao (string)
  - url (string)
  - imagem (objeto)

### Apagar
- método: DELETE
- uri: /parceiro/{id}
- token: sim