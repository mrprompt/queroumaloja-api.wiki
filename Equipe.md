### Listar
- método: GET
- uri: /equipe/

### Cadastrar
- método: POST
- uri: /equipe/
- parâmetros:
  - nome (string)
  - cargo (string)
  - email (string)
  - imagem (objeto)

### Atualizar
- método: PUT
- uri: /equipe/{id}
- parâmetros:
  - nome (string)
  - cargo (string)
  - email (string)
  - imagem (objeto)

### Apagar
- método: DELETE
- uri: /equipe/{id}