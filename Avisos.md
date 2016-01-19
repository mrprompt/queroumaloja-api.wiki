### Listar
- uri: /aviso
- método: get
- token: não

### Visualizar
- uri: /aviso/{id}
- método: get
- token: não

### Cadastrar
- uri: /aviso
- método: post
- token: sim
- campos
  - titulo (string)
  - conteudo (string)
  - tipo (string)
  - inicio (DateTime)
  - fim (DateTime)

### Atualizar
- uri: /aviso/{id}
- método: put
- token: sim
- campos
  - titulo (string)
  - conteudo (string)
  - tipo (string)
  - inicio (DateTime)
  - fim (DateTime)

### Apagar
- uri: /aviso/{id}
- método: delete
- token: sim