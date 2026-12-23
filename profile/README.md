# Wave Solutions

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-512BD4?style=flat-square)
![WPF](https://img.shields.io/badge/WPF-512BD4?style=flat-square)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square)
![Angular](https://img.shields.io/badge/Angular-BD002E?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square)

Desenvolvemos software à medida para equipas comerciais, de produção e de logística. Criamos portais web, aplicações para Windows e Android e serviços que ligam as plataformas dos nossos clientes a sistemas como o PHC e o Wave Link.

## Repositórios

| Cliente | Categoria | Repositório | Para que serve | Arquivado |
| --- | --- | --- | --- | :---: |
| Arnoia | Faturação | [`Arnoia-Webservice`][arnoia] | Disponibiliza uma API para consultar as faturas de um cliente entre duas datas e obter cada documento em PDF. | |
| JF Metal | Orçamentação | [`JFMetal-BudgetImporter`][jfmetal] | Lê orçamentos em Excel e grava as linhas, os preços, os custos e as margens no SQL Server. | |
| Raiz Da Terra | Produção | [`RaizDaTerra-ProductionControl`][producao] | Regista o tempo dedicado a cada tarefa na produção de plantas e permite analisar os resultados por setor e período. | |
| Raiz Da Terra | Expedição | [`RaizDaTerra-ShippingControl`][expedicao] | Repositório para o controlo de expedição da Raiz da Terra. Ainda não contém código. | |
| Soazilope | Gestão comercial | [`Soazilope-CustomersPortal`][soazilope] | Permite aos vendedores pesquisar, criar e atualizar fichas de clientes no PHC e definir a ordem das visitas em cada rota. | |
| SRL | Expedição | [`SRL-Touch-Expedition`][srl] | Permite aos operadores preparar encomendas do PHC nos terminais de armazém, registar caixas e imprimir etiquetas. | |
| Metaloviana | Orçamentação | [`Metaloviana-PDFImporter`][metaloviana] | Converte os PDF de valorização da Cortizo em ficheiros CSV com os perfis, os acessórios e os totais de cada documento. | ✅ |
| Rovo | eCommerce | [`Rovo-Connected`][rovo] | Importa automaticamente as encomendas aprovadas na Rovo para o Wave Link e evita registos duplicados. | ✅ |

Os oito repositórios de projetos são privados. O repositório público [`.github`][perfil] contém o README do perfil da organização.

## Tecnologias utilizadas

| Cliente | Repositório | Tecnologias |
| --- | --- | --- |
| Arnoia | [`Arnoia-Webservice`][arnoia] | C#, .NET Framework 4.6.1, ASP.NET Web API 2, IIS e SQL Server. |
| JF Metal | [`JFMetal-BudgetImporter`][jfmetal] | C#, .NET Framework 4.8, WPF, NPOI para ler ficheiros Excel e SQL Server. |
| Raiz Da Terra | [`RaizDaTerra-ProductionControl`][producao] | Angular 15 e TypeScript na interface web. C#, ASP.NET Core 6, Entity Framework Core e SQL Server no servidor. |
| Soazilope | [`Soazilope-CustomersPortal`][soazilope] | C#, .NET Framework 4.6.1, ASP.NET MVC 5, Razor, Bootstrap, jQuery e SQL Server. |
| SRL | [`SRL-Touch-Expedition`][srl] | Angular 16 e TypeScript nos terminais web, Kotlin e Jetpack Compose na aplicação Android. A API utiliza C#, ASP.NET Core 7 e SQL Server. |
| Metaloviana | [`Metaloviana-PDFImporter`][metaloviana] | C#, .NET Framework 4.8, WPF e Aspose.PDF para extrair tabelas de documentos PDF. |
| Rovo | [`Rovo-Connected`][rovo] | C# e .NET Framework 4.8, com um serviço Windows para importar encomendas e uma aplicação WPF para configurar e acompanhar o serviço. |

[soazilope]: https://github.com/WaveSolutionsPT/Soazilope-CustomersPortal
[arnoia]: https://github.com/WaveSolutionsPT/Arnoia-Webservice
[jfmetal]: https://github.com/WaveSolutionsPT/JFMetal-BudgetImporter
[metaloviana]: https://github.com/WaveSolutionsPT/Metaloviana-PDFImporter
[rovo]: https://github.com/WaveSolutionsPT/Rovo-Connected
[producao]: https://github.com/WaveSolutionsPT/RaizDaTerra-ProductionControl
[srl]: https://github.com/WaveSolutionsPT/SRL-Touch-Expedition
[expedicao]: https://github.com/WaveSolutionsPT/RaizDaTerra-ShippingControl
[perfil]: https://github.com/WaveSolutionsPT/.github
