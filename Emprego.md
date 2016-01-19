### Listar
- uri: /emprego
- método: get
- token: não

### Visualizar
- uri: /emprego/{id}
- método: get
- token: não

### Criar
- uri: /emprego
- método: post
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - tags (string - separados por vírgula)
  - salario (real)

### Editar
- uri: /emprego/{id}
- método: put
- token: sim
- parâmetros:
  - titulo (string)
  - descricao (string)
  - tags (string - separados por vírgula)
  - salario (real)

### Apagar
- uri: /emprego/{id}
- método: delete
- token: sim