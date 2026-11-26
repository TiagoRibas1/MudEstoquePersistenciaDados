# MudEstoquePersistenciaDados

Aplicação web para gestão e controlo de inventário desenvolvida na plataforma **.NET** com **C#** e **Blazor**, estruturada em camadas e com persistência de dados relacional.

## Funcionalidades e Estrutura do Projeto

* **Gestão de Entidades (`Models`):** Controlo completo de Produtos, Categorias, Fornecedores, Estoque e Movimentações de Estoque.
* **Persistência de Dados (`Data`):** Integração com base de dados através do **Entity Framework Core** (`EstoqueDbContext`).
* **Validação e Mapeamento (`ViewModels`):** Camada intermediária com validações via *Data Annotations* (`[Required]`, `[MaxLength]`) e conversão bidirecional entre entidades e formulários (`DaEntidade` / `ParaEntidade`).
* **Regras de Negócio (`Services`):** Arquitetura desacoplada orientada a interfaces (`ICategoriaService`, `IFornecedorService`, `IProdutoService`).
* **Interface Web (`Components`):** Páginas e layouts interativos desenvolvidos com componentes Razor.

## Tecnologias Utilizadas

* C# / .NET
* ASP.NET Blazor
* Entity Framework Core
