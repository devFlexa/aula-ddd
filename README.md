# MiniLoja em C# · SOLID e modelagem de domínio

**Aula avançada · .NET 8 · Dois programas de console independentes**

Uma loja muda sua política de desconto com frequência. Já a regra que impede confirmar um pedido vazio deve valer sempre. Onde cada decisão deveria ficar?

## Objetivos de aprendizagem

Comparar uma regra intercambiável com uma regra de domínio, identificar o papel da injeção por construtor e observar o que muda quando um pedido é confirmado.

## Percurso sugerido

```text
index.html                aula interativa de SOLID
MiniLojaSolid/Program.cs  descontos e notificações no checkout
aula_ddd_interativa.html  aula interativa de DDD
MiniLojaDDD/Program.cs    dinheiro, pedido e confirmação
```

Abra os arquivos HTML no navegador. Para os exemplos em C#, instale o SDK .NET 8 e execute os comandos na raiz do repositório. Não são necessários banco de dados, credenciais ou serviços externos.

### 1. Variar o desconto

```sh
dotnet run --project MiniLojaSolid
```

Em [MiniLojaSolid](MiniLojaSolid/README.md), acompanhe a criação de Checkout e observe como ele recebe uma política e um notificador. O exemplo usa um carrinho de R$ 200. Antes de executar, anote em qual objeto você procuraria a regra que altera o total.

### 2. Proteger o pedido

```sh
dotnet run --project MiniLojaDDD
```

Em [MiniLojaDDD](MiniLojaDDD/README.md), acompanhe os itens, o estado e os eventos do pedido. O repositório guarda objetos em memória. O evento fica registrado no processo e não é publicado em uma fila.

```mermaid
flowchart LR
    A[ConfirmarPedido] --> B[IPedidos]
    B --> C[PedidosEmMemoria]
    A --> D[Pedido]
    D --> E[PedidoConfirmado]
```

O exemplo permite distinguir a responsabilidade de localizar o pedido da responsabilidade de decidir se ele pode mudar de estado.

## Verificação

```sh
dotnet run --project MiniLojaSolid -- --test
dotnet run --project MiniLojaDDD -- --test
```

As verificações ficam nos próprios programas. Um cenário inválido que não for rejeitado interrompe a execução. O [workflow](.github/workflows/verificar.yml) executa cada projeto separadamente.

## Para discutir

O que precisaria continuar verdadeiro se uma nova política de desconto fosse introduzida? Que teste mostraria se a tentativa de confirmar um pedido duas vezes altera o estado? Trabalhe em uma cópia e preserve os exemplos iniciais.
