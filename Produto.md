### Listar
- método: GET
- uri: /produto/
- token: não

### Adicionar
- método: POST
- uri: /produto/
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - imagem (objeto)
  - codigo (string)
  - valor (numeral)
  - categoria (objeto)
    - titulo

### Atualizar
- método: PUT
- uri: /produto/{id}
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - imagem (objeto)
  - codigo (string)
  - valor (numeral)
  - categoria (objeto)
    - titulo

### Apagar
- método: DELETE
- uri: /produto/{id}
- token: sim