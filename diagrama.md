# Diagrama de Funcionalidades - Baozi Store

```mermaid
flowchart LR

usecaseDiagram
actor "Usuário da API" as Usuario

rectangle "Sistema Baozi Store" {
    package "Gestão de Clientes" {
        (Cadastrar Cliente) as UC1
        (Listar Clientes) as UC2
        (Consultar Cliente por ID) as UC3
        (Atualizar Cliente) as UC4
        (Excluir Cliente) as UC5
    }

    package "Gestão de Produtos" {
        (Cadastrar Produto) as UP1
        (Listar Produtos) as UP2
        (Consultar Produto por ID) as UP3
        (Atualizar Produto) as UP4
        (Excluir Produto) as UP5
    }

    package "Gestão de Pedidos" {
        (Cadastrar Pedido) as UO1
        (Listar Pedidos) as UO2
        (Consultar Pedido por ID) as UO3
        (Atualizar Pedido) as UO4
        (Excluir Pedido) as UO5
    }
}

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3
Usuario --> UC4
Usuario --> UC5

Usuario --> UP1
Usuario --> UP2
Usuario --> UP3
Usuario --> UP4
Usuario --> UP5

Usuario --> UO1
Usuario --> UO2
Usuario --> UO3
Usuario --> UO4
Usuario --> UO5

```
