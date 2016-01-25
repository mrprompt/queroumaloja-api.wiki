### Listar
- método: GET
- uri: /produto/

### Adicionar
- método: POST
- uri: /produto/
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