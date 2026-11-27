
# Diagrama de Funcionalidades - Baozi Store

```mermaid
flowchart LR
    ator["Atendente / Operador<br/>(Postman / Cliente HTTP)"]
    bd[("Banco de Dados Relacional<br/>(H2 / JPA)")]

    subgraph sistema["Sistema Baozi Store (API REST - MVC)"]
        direction TB

        subgraph uc_prod["Gestão de Produtos (/produtos)"]
            P1(["Cadastrar Produto<br/>POST /produtos"])
            P2(["Listar Produtos<br/>GET /produtos"])
            P3(["Consultar Produto por ID<br/>GET /produtos/{id}"])
            P4(["Atualizar Produto<br/>PUT /produtos/{id}"])
            P5(["Excluir Produto<br/>DELETE /produtos/{id}"])
        end

        subgraph uc_cli["Gestão de Clientes (/clientes)"]
            C1(["Cadastrar Cliente<br/>POST /clientes"])
            C2(["Listar Clientes<br/>GET /clientes"])
            C3(["Consultar Cliente por ID<br/>GET /clientes/{id}"])
            C4(["Atualizar Cliente<br/>PUT /clientes/{id}"])
            C5(["Excluir Cliente<br/>DELETE /clientes/{id}"])
        end

        subgraph uc_ped["Gestão de Pedidos (/pedidos)"]
            O1(["Registrar Pedido Simples<br/>POST /pedidos"])
            O2(["Listar Pedidos<br/>GET /pedidos"])
            O3(["Consultar Pedido por ID<br/>GET /pedidos/{id}"])
            O4(["Atualizar Pedido<br/>PUT /pedidos/{id}"])
            O5(["Excluir Pedido<br/>DELETE /pedidos/{id}"])
            V1(["Validar Cliente, Produto<br/>e Quantidade"])
        end
    end

    ator --> P1 & P2 & P3 & P4 & P5
    ator --> C1 & C2 & C3 & C4 & C5
    ator --> O1 & O2 & O3 & O4 & O5

    O1 -. "<<include>>" .-> V1
    O4 -. "<<include>>" .-> V1

    P1 & P2 & P3 & P4 & P5 --> bd
    C1 & C2 & C3 & C4 & C5 --> bd
    O1 & O2 & O3 & O4 & O5 --> bd
```
