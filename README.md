# OrdemDeServico — sistema de ordens de serviço

Projeto acadêmico de aplicação desktop para praticar operações de gestão de clientes, aparelhos e ordens de serviço com interface gráfica e banco de dados.

## Tecnologias

- C# / .NET Framework 4.8
- Windows Forms (WinForms)
- MySQL, com dependência MySql.Data
- Visual Studio

## Organização do projeto

| Arquivos | Responsabilidade |
| --- | --- |
| Programa e formulários | Inicialização e interface gráfica |
| TelaCliente.cs | Tela de clientes |
| TelaAparelho.cs | Tela de aparelhos |
| TelaOS.cs e OrdemServico.cs | Telas e operações de ordens de serviço |
| Conexao.cs e App.config | Configuração e acesso ao banco |
| ServicePoint(1).sql | Script SQL do projeto |
| relatorio.pdf | Documentação do projeto |

## Configuração

1. Abra `Ordens de Serviço.sln` no Visual Studio no Windows, com a carga de trabalho de desenvolvimento desktop .NET e o .NET Framework 4.8.
2. Restaure as dependências NuGet descritas no projeto e em `packages.config`.
3. Revise o script `ServicePoint(1).sql` antes de importá-lo em um banco MySQL de desenvolvimento.
4. Ajuste a configuração da conexão local sem publicar credenciais reais.
5. Compile e execute pelo Visual Studio.

**Estado:** projeto acadêmico. Os passos de instalação e a execução não foram validados em ambiente local; revise a configuração e utilize apenas dados de demonstração.
