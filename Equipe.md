### Listar
- método: GET
- uri: /equipe/
- token: não

### Cadastrar
- método: POST
- uri: /equipe/
- token: sim
- parâmetros:
  - nome (string)
  - cargo (string)
  - email (string)
  - imagem (objeto)

### Atualizar
- método: PUT
- uri: /equipe/{id}
- token: sim
- parâmetros:
  - nome (string)
  - cargo (string)
  - email (string)
  - imagem (objeto)

### Apagar
- método: DELETE
- token: sim
- uri: /equipe/{id}