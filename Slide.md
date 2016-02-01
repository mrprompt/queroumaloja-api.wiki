### Listar
- método: GET
- uri: /slide/
- token: não

### Adicionar
- método: POST
- uri: /slide/
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - endereco (string)
  - imagem (objeto)

### Atualizar
- método: PUT
- uri: /slide/{id}
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - endereco (string)
  - imagem (objeto)

### Apagar
- método: DELETE
- uri: /slide/{id}
- token: sim