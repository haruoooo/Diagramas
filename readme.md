```mermaid
flowchart TB
    %% ======= CONTEXTO DO CLIENTE =======
    subgraph Client["Cliente (Swagger UI / Postman / Front)"]
        user[Chamadas HTTP REST para a API]
    end

    %% ======= CAMADA API =======
    subgraph API["RiscoApostaV2.API (ASP.NET Core Web API)"]
        controllers["Controllers: UsersController; AtendimentosController; RelatoriosController; IntegracoesController (tag Swagger: Feriados)"]
        program["Program.cs: Dependency Injection; Swagger (Swashbuckle); CORS; Middlewares; MapControllers"]
    end

    %% ======= CAMADA DE NEGÓCIO =======
    subgraph Business["RiscoApostaV2.Business (Serviços de domínio)"]
        userSvc["UserService (CRUD de usuários; paginação e filtros)"]
        atdSvc["AtendimentoConsultaService (CRUD; filtros; validações)"]
        relSvc["RelatoriosService (Relatório: usuários sem atendimento; Relatório: alto risco)"]
        feriadosSvc["FeriadosService (integração Nager.Date via HttpClient)"]
        automapperProfiles["AutoMapper Profiles (mapeamentos entre Entidades e DTOs)"]
    end

    %% ======= CAMADA DE ACESSO A DADOS =======
    subgraph Data["RiscoApostaV2.Data (EF Core / Repositórios / Contexto)"]
        dbctx["AppDbContext (DbSets: AppUser, AtendimentoConsulta, EventoRisco; OnModelCreating: mapeamentos Oracle)"]
        userRepo["UserRepository (queries, paginação e persistência de AppUser)"]
        atdRepo["AtendimentoConsultaRepository (queries e persistência de AtendimentoConsulta)"]
        migrations["Migrations (EF Core) para criação/alteração de schema no Oracle"]
    end

    %% ======= CAMADA DE MODELO =======
    subgraph Model["RiscoApostaV2.Model (Entidades e DTOs)"]
        entidades["Entidades: AppUser; AtendimentoConsulta; EventoRisco"]
        dtos["DTOs: UserCreateDto; UserReadDto; UserUpdateDto; AtendimentoConsultaCreateDto; AtendimentoConsultaReadDto; AtendimentoConsultaUpdateDto; UserSemAtendimentoDto; UserAltoRiscoDto; FeriadoDto"]
    end

    %% ======= SISTEMAS EXTERNOS =======
    oracle[(Oracle Database<br/>Schemas e Tabelas: APP_USER; ATENDIMENTO_CONSULTA; EVENTO_RISCO)]
    nager["Nager.Date API (PublicHolidays: feriados por ano/país)"]

    %% ======= FLUXOS =======
    user -->|HTTP REST| controllers

    controllers -->|Orquestra chamadas de domínio| userSvc
    controllers --> atdSvc
    controllers --> relSvc
    controllers --> feriadosSvc

    controllers -->|Mapeamentos| automapperProfiles
    controllers --> dtos

    userSvc --> userRepo
    atdSvc  --> atdRepo
    relSvc  --> userRepo
    relSvc  --> atdRepo

    userRepo --> dbctx
    atdRepo  --> dbctx
    dbctx -->|EF Core Provider Oracle| oracle

    feriadosSvc -->|HttpClient| nager

    %% ======= RELAÇÕES COM O MODELO =======
    userRepo --> entidades
    atdRepo  --> entidades
    relSvc   --> dtos
    userSvc  --> dtos
    atdSvc   --> dtos

    %% ======= ESTILOS =======
    classDef layer fill:#f8fbff,stroke:#9ab7d3,stroke-width:1px;
    classDef core fill:#e8f5ff,stroke:#0b74de,stroke-width:1.5px;
    classDef ext fill:#eefaf0,stroke:#1d9a50,stroke-width:1.5px;
    classDef db  fill:#fff5e6,stroke:#f28c00,stroke-width:1.5px;

    class API,Business,Data,Model layer;
    class controllers,program,userSvc,atdSvc,relSvc,feriadosSvc,automapperProfiles,dbctx,userRepo,atdRepo,entidades,dtos core;
    class nager ext;
    class oracle db;
```
