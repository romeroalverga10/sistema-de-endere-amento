# sistema-de-endere-amento
# WMS — Sistema de Endereçamento

Sistema de gerenciamento de endereços de armazém desenvolvido em Java,
seguindo o padrão arquitetural MVC e o paradigma de orientação a objetos.

## Como executar

### Opção A — JAR pré-compilado
```
java -jar wms-enderecamento.jar
```

### Opção B — Compilar do zero (requer JDK 17+)
```bash
mkdir -p out
javac -d out $(find src -name "*.java")
java -cp out wms.Main
```

## Estrutura do projeto
```
src/main/java/wms/
├── Main.java                          ← Ponto de entrada / wiring de dependências
├── model/
│   ├── Endereco.java                  ← Entidade principal
│   └── OperacaoResultado.java         ← Value Object para retorno de operações
├── repository/
│   ├── EnderecoRepository.java        ← Interface (contrato de acesso a dados)
│   └── EnderecoRepositoryMemoria.java ← Implementação em memória (LinkedHashMap)
├── service/
│   └── EnderecoService.java           ← Regras de negócio
├── controller/
│   └── EnderecoController.java        ← Mediação View ↔ Service (loop MVC)
├── view/
│   └── ConsoleView.java               ← Toda a I/O com o usuário
└── util/
    └── DataLoader.java                ← Carga dos dados iniciais do armazém
```

## Funcionalidades
- Listar todos / vazios / ocupados
- Buscar por código de endereço
- Buscar por código de produto
- Filtrar por corredor
- Adicionar produto (reposição)
- Alterar produto
- Remover produto (com confirmação)
- Cadastrar novo endereço
- Excluir endereço (apenas se vazio)

## Formato dos endereços
`<CORREDOR><LADO><POSIÇÃO>` — ex: `03RE01`, `07LG05`, `19RA02`
- **Corredor**: número (2 dígitos)
- **Lado**: letras (RE = Right/Este, LE = Left/Este, RG, LG, RA, LA, RB, LB…)
- **Posição**: número sequencial

## Padrão MVC aplicado

```
[ ConsoleView ]  ←→  [ EnderecoController ]  →  [ EnderecoService ]  →  [ EnderecoRepository ]
   (View)                  (Controller)               (Service)              (Repository)
```
