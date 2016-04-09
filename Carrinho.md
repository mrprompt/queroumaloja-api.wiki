### Listar
- uri: /carrinho
- método: get
- token: sim

### Visualizar
- uri: /carrinho/{id}
- método: get
- token: sim

### Criar
- uri: /carrinho
- método: post
- token: sim
- parâmetros
  - token (string)
  - tipo (string "local" | "pagarme" | "pagseguro")
  - valor (real)
  - entrega: (objeto)
    - modalidade: (string) ['pac', 'sedex', 'transportadora', 'moto', 'proprio', 'outro', 'nenhuma']
    - valor: (real)
  - items (array)
    - produto (string)
    - quantidade (inteiro)

### Atualizar
- uri: /carrinho/{id}
- método: put
- token: sim
- parâmetros (mesmos de criar)

### Apagar
- uri: /carrinho/{id}
- método: delete
- token: sim