### Listar
- método: GET
- uri: /parceiro/

### Cadastrar
- método: POST
- uri: /parceiro/
- parâmetros:
  - nome (string)
  - atuacao (string)
  - url (string)
  - imagem (objeto)

### Atualizar
- método: PUT
- uri: /parceiro/{id}
- parâmetros:
  - nome (string)
  - atuacao (string)
  - url (string)
  - imagem (objeto)

### Apagar
- método: DELETE
- uri: /parceiro/{id}