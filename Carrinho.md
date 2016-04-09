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
  - comprador: (hash)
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
- parâmetros
  - token (string)
  - valor (inteiro)
  - produto (string)
  - quantidade (inteiro)

### Apagar
- uri: /carrinho/{id}
- método: delete
- token: sim