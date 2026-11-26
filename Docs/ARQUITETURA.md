# Arquitetura

Documento de arquitetura do Análise Jogos Caixa: camadas, padrões de projeto,
decisões, fluxos principais e ambientes. Descreve a solução sem expor as regras
de negócio implementadas no repositório privado.

> **Contexto:** projeto de estudo para **levar uma aplicação full stack à
> nuvem** — e para **validar o uso de IA no desenvolvimento**, com a análise e
> as decisões conduzidas por mim (Marcelo Dávila). O tema (Mega Sena) é o
> pretexto para exercitar modelagem de dados, API REST, SPA, autenticação,
> deploy e operação — ver
> [Propósito de aprendizado](#propósito-de-aprendizado).

## Visão geral

Aplicação web em duas camadas, com autenticação delegada a um provedor OIDC e
persistência relacional.

```mermaid
flowchart LR
    N[Navegador<br/>React + Vite] -->|HTTPS| G[nginx]
    G -->|/api| B[Backend<br/>ASP.NET Core .NET 9]
    G -->|/realms, /resources| K[Keycloak]
    B -->|EF Core / Pomelo| D[(MySQL 8)]
    B -->|HTTPS| E[Espelhos públicos<br/>GitHub / Resultado Mega]
    L[Importação manual<br/>ambiente local] -.->|HTTP| C[API oficial da Caixa]
    K --> KP[(Postgres do Keycloak)]
```

| Componente | Responsabilidade                                                        |
|------------|-------------------------------------------------------------------------|
| Frontend   | SPA React que consome a API e conduz o login OIDC                        |
| nginx      | TLS, arquivos estáticos do frontend e proxy de `/api`, `/realms`, `/resources` |
| Backend    | API REST: importação, estatísticas, apostas, desdobramentos, doação e atualização automática |
| MySQL      | Loterias, concursos, dezenas, apostas, grupos e validações                |
| Keycloak   | Identidade, cadastro, login e emissão dos tokens                         |
| Espelhos públicos | Fontes dos resultados consultadas pela EC2 (GitHub e Resultado Mega) |
| Ambiente local | Importação manual da API da Caixa e de planilhas |

> A API oficial da Caixa bloqueia IPs de datacenter (a EC2 recebe 403). Por isso
> a importação manual continua local e a produção usa dois espelhos públicos
> independentes, com validação cruzada das dezenas.

## Camadas

### Backend (ASP.NET Core)

```mermaid
flowchart TB
    A[Controllers] --> S[Services]
    S --> D[Data / EF Core]
    D --> DB[(MySQL)]
    A --> DTO[Model / Dto]
    S --> M[Model / Entidades]
```

- **Controllers** — expõem os endpoints REST e a autorização (`[Authorize]` nas
  rotas de aposta e de grupo). Não contêm regra de negócio.
- **Services** — concentram os casos de uso: importação, estatística, aposta,
  grupo de desdobramento, doação e atualização automática.
- **Data** — `DbContext` (EF Core + Pomelo) e migrations versionadas.
- **Model** — entidades de loteria, concurso, aposta e grupo de desdobramento,
  além de DTOs de entrada/saída que mantêm a API desacoplada das entidades.

O modelo de concursos e apostas inclui a dimensão **Loteria**. O número do
concurso é único dentro de cada modalidade, portanto `Concurso` é identificado
por `(LoteriaId, Numero)`. A Mega Sena é a modalidade cadastrada atualmente.

Um **GrupoDesdobramento** é uma entidade independente de `Aposta`: registra o
conjunto de dezenas e pode ser associado a várias apostas. As apostas podem
manter o vínculo com o grupo de origem; cada grupo e cada aposta pertencem a um
usuário e a uma loteria.

### Frontend (React + TypeScript)

```mermaid
flowchart TB
    P[pages] --> C[components]
    P --> H[hooks]
    P --> SV[services]
    H --> SV
    SV --> API[(API REST)]
```

- **pages** — uma página por funcionalidade (dashboard, concursos, estatísticas,
  simulação, desdobramento, validação e apostas).
- **components** — elementos reutilizáveis (menu de autenticação, doação Pix).
- **hooks** — estado de autenticação por cima do `keycloak-js`.
- **services** — cliente HTTP (`api.ts`) e configuração do Keycloak
  (`autenticacao.ts`). O token é injetado apenas nas rotas autenticadas.
- **types.ts** — tipos TypeScript que espelham os DTOs da API.

## Padrões de projeto

Padrões usados de forma pragmática: o objetivo é deixar cada responsabilidade
em um lugar previsível, sem cerimônia que não traga benefício.

### Backend (.NET)

| Padrão | Onde aparece | Para que serve |
|--------|--------------|----------------|
| **Injeção de dependência** | `Program.cs` registra serviços e `DbContext`; controllers e serviços recebem as dependências pela própria assinatura | Inverte o controle da criação dos objetos e permite variar a configuração por ambiente |
| **Camadas / Service Layer** | `Controllers` (HTTP) → `Services` (regra) → `Data` (persistência) | Separa protocolo, regra de negócio e acesso a dados |
| **DTO** | `Model/Dto` | A API expõe contratos próprios; as entidades do banco não vazam na resposta |
| **Repository + Unit of Work** | os `DbSet` do EF Core funcionam como repositórios e `SaveChangesAsync` como unidade de trabalho | Encapsula o acesso ao MySQL e concentra a consistência em uma operação |
| **Transação explícita** | `ImportarStream`: `BeginTransaction` com `Commit`/`Rollback` em `try/catch/finally` | Garante que a importação inteira grave ou nada |
| **Middleware (pipeline)** | `app.Use(...)` de erro global, além de `UseCors`, `UseAuthentication` e `UseAuthorization` | Trata exceções em um único ponto devolvendo JSON e garante a ordem correta do pipeline |
| **Adapter** | `AddJwtBearer` integrando o Keycloak (OIDC) | Adapta um provedor externo de identidade à autenticação do ASP.NET Core |
| **Strategy** | backtest comparando "Mais sorteadas", "Mais atrasadas", "Simulador ponderado" e "Aleatória (controle)" sob a mesma contagem de acertos | Mede estratégias no mesmo cenário; hoje são vetores e índices, e podem evoluir para classes |
| **Builder** | `ServicoDoacao.MontarBrCode` monta o BR Code campo a campo (TLV) e fecha com CRC16 | Constrói um payload de estrutura fixa passo a passo |
| **Projeção / Data Mapper** | consultas com `Select(...)` direto para o DTO | Lê do banco apenas o necessário, sem carregar entidades |
| **Guard clause** | `ServicoAposta.ValidarDezenas` lança `ArgumentException`, traduzida em HTTP 400 pelo controller | Valida na entrada e devolve erro claro |
| **Migrations** | `Data/Migrations` | Versiona o esquema do banco junto com o código |
| **BackgroundService (Hosted Service)** | `ServicoAtualizacaoAutomatica` roda dentro da própria API | Executa a verificação periódica sem processo externo nem cron no servidor |
| **Strategy + Adapter** | `IFonteResultadosMegaSena` com `FonteGitHubMegaSena` e `FonteResultadoMega` | Duas origens independentes, normalizadas para o mesmo modelo; o importador cruza as respostas |
| **Scheduler / Agenda** | `AgendaAtualizacao` calcula a próxima execução | Consulta só no dia do sorteio, dentro da janela e no fuso configurado |
| **Reconciliação idempotente** | `ImportadorConcursosEspelho` lê o que já existe e grava só o que falta | Recupera atrasos e tolera execuções repetidas, sempre em transação |
| **Cache de validação** | `ApostaValidacoes` e `GrupoDesdobramentoValidacoes` | Evita recalcular o retrospecto a cada listagem; recalcula quando o histórico avança |

### Frontend (React + TypeScript)

| Padrão | Onde aparece | Para que serve |
|--------|--------------|----------------|
| **Custom Hook** | `useAutenticacao` | Encapsula estado, efeitos e ciclo de vida da autenticação |
| **Observer** | `observarAutenticacao` mantém um conjunto de ouvintes notificados quando o token muda | Desacopla o serviço de autenticação dos componentes |
| **Singleton preguiçoso** | uma única instância de `Keycloak` e a promessa `inicializacao` reaproveitada | Evita inicializações concorrentes e estado duplicado |
| **Decorator (wrapper)** | `requisicaoAutenticada` envolve `requisicao` e injeta o `Bearer` | Adiciona autenticação sem repetir código em cada chamada |
| **Módulo de serviço** | `services/api.ts` e `services/autenticacao.ts` exportam funções | Concentra o acesso à API e ao provedor de identidade |
| **Composição de componentes** | `App` orquestra as páginas; `components/` guarda os reutilizáveis | Mantém a interface montável e de leitura simples |
| **Máquina de estados simples** | união de tipos `Pagina` + renderização condicional | Navegação explícita sem dependência de roteador |
| **Autorização na UI (gatekeeping)** | itens de menu filtrados por perfil e checagem de login antes de navegar | Melhora a experiência; a autorização real acontece no backend |

### Princípios

- **Responsabilidade única:** cada serviço cuida de um assunto — importar da
  Caixa, importar planilha, calcular estatística, gerir apostas e grupos,
  atualizar resultados e montar a doação.
- **Injeção de dependência e interfaces onde há mais de uma implementação:**
  os serviços são injetados como classes concretas; a exceção é
  `IFonteResultadosMegaSena`, que permite combinar ou trocar as fontes de
  resultados.
- **Idioma do domínio:** entidades, DTOs, métodos e mensagens em pt-BR.

## Decisões de arquitetura

| # | Decisão | Motivo |
|---|---------|--------|
| 1 | **Backend separado do frontend** (API REST + SPA) | Permite evoluir a interface e a API de forma independente e manter a regra de negócio fora do bundle público. |
| 2 | **Delegar identidade ao Keycloak (OIDC)** | O projeto não armazena senhas; cadastro, confirmação de e-mail, MFA e futuros provedores sociais ficam no provedor. |
| 3 | **Aposta associada ao `sub` do token** | Identidade do usuário sem duplicar tabela de usuários no domínio. |
| 4 | **Validação do JWT no backend** | As rotas de aposta e de grupos não confiam no frontend: a autorização é verificada onde os dados são gravados. |
| 5 | **Chave Pix apenas no backend** | O backend monta o BR Code e expõe só o QR; a chave não vai para o bundle do frontend. |
| 6 | **Importação com busca binária na API da Caixa** | O endpoint da Caixa não informa o último concurso; a busca descobre o número atual. Gravação em transação única. |
| 7 | **Importação por planilha via upload multipart** | O navegador não expõe o caminho real do arquivo; o upload é o caminho funcional para o histórico completo. |
| 8 | **Backtest walk-forward com controle aleatório** | Mede as regras em concursos fora da amostra e contra um baseline, evitando conclusões por ajuste ao passado. |
| 9 | **Tudo em pt-BR no domínio** | Nomes de entidades, DTOs e mensagens seguem o idioma do produto. |
| 10 | **TLS e proxy no nginx** | Backend, banco e Keycloak ficam em rede interna; só o nginx é exposto. |
| 11 | **Dimensão de loteria** | Evita assumir que números de concursos são globais; a chave do concurso inclui a modalidade. |
| 12 | **Grupo de desdobramento separado da aposta** | Um grupo pode originar várias apostas e mantém seus próprios dados e validação. |
| 13 | **Espelhos públicos na produção** | A Caixa bloqueia IPs de datacenter; dois espelhos independentes, com cruzamento das dezenas, mantêm a atualização sem depender da máquina local. |
| 14 | **Verificação só em dias de sorteio** | O calendário da Caixa muda; a data do próximo concurso vem da fonte e a janela evita consultas em dias sem sorteio. |
| 15 | **Importação manual local como reserva** | Mantém a API oficial disponível para o histórico completo e para recuperar eventuais atrasos. |
| 16 | **Chaves compostas nas tabelas de dezenas** | Impedem dezena repetida e vínculo com grupo de outro usuário/loteria por construção. |
| 17 | **Validação persistida por aposta/grupo** | Evita varrer o histórico a cada listagem; recalcula só quando o histórico avança. |

## Fluxos

### Importação de concursos

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as API (Controllers)
    participant S as ServicoImportacaoCaixa
    participant C as API da Caixa
    participant D as MySQL

    U->>F: Aba Concursos → Importar (N) / Localizar arquivo
    F->>A: POST /api/concursos/importacao(-upload)
    A->>S: importar(quantidade | arquivo)
    S->>C: GET resultados oficiais
    C-->>S: concursos e dezenas
    S->>D: grava em transação única
    D-->>S: ok
    S-->>A: resumo da importação
    A-->>F: concursos importados
    F-->>U: lista atualizada
```

> Esse fluxo é **manual e local**; em produção as rotas de importação respondem
> 403. A atualização de produção é feita pelo fluxo automático abaixo.

### Atualização automática de concursos

```mermaid
sequenceDiagram
    participant S as ServicoAtualizacaoAutomatica
    participant A as AgendaAtualizacao
    participant I as ImportadorConcursosEspelho
    participant G as Fonte GitHub
    participant R as Fonte Resultado Mega
    participant D as MySQL

    S->>A: próxima execução (data do sorteio + janela)
    A-->>S: horário
    S->>I: atualizar
    I->>G: último concurso + próximo concurso
    I->>R: último concurso + próximo concurso
    G-->>I: dezenas e ordem do sorteio
    R-->>I: dezenas
    I->>I: cruza as dezenas e valida
    I->>D: grava só o que falta (transação)
    D-->>I: ok
```

A verificação inicial descobre a data do próximo sorteio e recupera eventuais
concursos perdidos. Fora da janela do sorteio não há consultas externas, exceto
essa verificação inicial e uma tentativa de recuperação se o resultado atrasar.

### Simulação e conferência de apostas

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as API
    participant S as ServicoEstatistica / ServicoAposta
    participant D as MySQL

    U->>F: Simular (dezenas, quantidade)
    F->>A: GET /api/estatisticas/simulacao
    A->>S: gera combinações seguindo padrões reais
    S->>D: lê histórico de concursos
    S-->>A: combinações + retrospecto
    A-->>F: resultado
    U->>F: Salvar aposta (logado)
    F->>A: POST /api/apostas/simuladas (Bearer token)
    A->>S: valida e grava para o "sub" do token
    S->>D: insere Aposta + ApostaDezena
    A-->>F: aposta com conferência de acertos
```

### Desdobramento e grupo

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as API
    participant S as Serviços
    participant D as MySQL

    U->>F: Configura um desdobramento
    F->>A: GET /api/estatisticas/desdobramento
    A->>S: solicita o resultado
    S->>D: consulta o histórico
    S-->>A: grupo e apostas gerados
    A-->>F: resultado do desdobramento
    U->>F: Salva o grupo ou uma aposta (logado)
    F->>A: POST /api/grupos ou /api/apostas/simuladas
    A->>S: valida usuário e loteria
    S->>D: persiste grupo e vínculos
    A-->>F: confirmação
```

## Ambientes

### Local

```mermaid
flowchart LR
    N[Navegador :5173] --> V[Vite dev server]
    V -->|proxy/Bearer| B[Backend :5057]
    B --> D[(MySQL local)]
    B -->|importação manual| C[API da Caixa]
    N -.->|OIDC| K[Keycloak local :8080]
```

### Produção

```mermaid
flowchart LR
    N[Navegador] -->|HTTPS| G[nginx<br/>Let's Encrypt]
    G -->|arquivos estáticos| N
    G -->|/api| B[Backend ASP.NET<br/>rede interna]
    G -->|/realms, /resources| K[Keycloak<br/>rede interna]
    B --> D[(MySQL)]
    B -->|HTTPS| E[Espelhos públicos<br/>GitHub / Resultado Mega]
    K --> KP[(Postgres)]
```

- Um único domínio com HTTPS serve frontend, API e Keycloak (o último apenas por
  rotas de proxy).
- Banco e Keycloak não têm porta exposta publicamente.
- A atualização automática roda dentro do backend, **só nos dias de sorteio**;
  a verificação inicial recupera concursos perdidos.
- A importação manual da Caixa fica restrita ao ambiente local.
- O endereço público da instância é mantido por DDNS com um timer do `systemd`.

## Configuração

Valores sensíveis **nunca** ficam no código ou no repositório; vêm de variáveis
de ambiente. Somente os nomes são documentados:

| Variável | Uso |
|----------|-----|
| `ANALISE_JOGOS_CAIXA_CONNECTION` | Conexão com o MySQL |
| `ANALISE_JOGOS_CAIXA_AUTENTICACAO_URL` | URL do Keycloak para o backend |
| `ANALISE_JOGOS_CAIXA_AUTENTICACAO_REALM` | Realm OIDC |
| `ANALISE_JOGOS_CAIXA_AUTENTICACAO_CLIENTE_ID` | Audience/cliente do token |
| `ANALISE_JOGOS_CAIXA_CHAVE_PIX` | Chave Pix usada para montar o BR Code |
| `ANALISE_JOGOS_CAIXA_ATUALIZACAO_AUTOMATICA` | Liga/desliga a atualização automática |
| `ANALISE_JOGOS_CAIXA_ATUALIZACAO_INTERVALO_MINUTOS` | Intervalo entre tentativas dentro da janela |
| `ANALISE_JOGOS_CAIXA_ATUALIZACAO_HORARIOS` / `..._JANELA_HORAS` / `..._FUSO_HORARIO` | Agenda das verificações |
| `ANALISE_JOGOS_CAIXA_ATUALIZACAO_FONTE_GITHUB` / `..._FONTE_RESULTADOMEGA` | URLs das fontes (opcionais) |
| `VITE_AUTENTICACAO_URL` / `VITE_AUTENTICACAO_REALM` / `VITE_AUTENTICACAO_CLIENTE_ID` | Configuração OIDC do frontend |

## Segurança

- O repositório público **não contém** código-fonte, credenciais, strings de
  conexão, domínios internos nem dados de usuários.
- O token OIDC é mantido apenas em memória no frontend e validado no backend;
  apostas e grupos pertencem ao usuário autenticado.
- A doação Pix é montada no servidor; a chave não é embutida no bundle.
- As fontes públicas da atualização automática são consultadas apenas para
  leitura, sem credenciais.
- Nenhum endpoint administrativo ou de reset de senha é exposto publicamente.

## Propósito de aprendizado

O projeto existe para **aprender a colocar uma aplicação full stack na nuvem**
— do banco à tela, passando por autenticação, deploy e operação. O tema da Mega
Sena é o pretexto para exercitar um ciclo completo de desenvolvimento, e não uma
tentativa de prever sorteios.

O que foi praticado:

- **Modelagem de dados** relacional com migrations versionadas.
- **API REST** em .NET organizada em camadas, com DTOs, tratamento de erro
  centralizado e rotas autenticadas.
- **SPA** em React consumindo a API e conduzindo o login OIDC.
- **Identidade** delegada a um Keycloak próprio — a aplicação não guarda senhas.
- **Deploy em nuvem (AWS EC2)** com nginx como proxy reverso e HTTPS via
  Let's Encrypt.
- **Operação:** serviço mantido pelo `systemd`, atualização de IP por DDNS,
  backup antes do deploy e segredos apenas em variáveis de ambiente.
- **Integração e agendamento:** atualização por fontes públicas independentes,
  com validação cruzada e execução apenas nos dias de sorteio.
- **Custo:** infraestrutura enxuta e doação Pix voluntária para o break-even.

A escolha de manter a aplicação em uma EC2, em vez de um PaaS, foi deliberada:
o objetivo é entender na prática as peças que normalmente ficam escondidas —
proxy reverso, certificado, serviços do sistema, processo de publicação e
configuração por ambiente.

### Uso de IA

O projeto também serviu para **validar o uso de IA no desenvolvimento**. A IA
foi usada como ferramenta de implementação, documentação e revisão, sempre sob
direção humana: a análise do problema, o escopo, as decisões de arquitetura, os
critérios de qualidade e a revisão final foram conduzidos por mim (Marcelo
Dávila). O objetivo foi medir, na prática, o ganho de produtividade, os pontos
em que a ferramenta erra e o quanto de revisão crítica o uso de IA exige para
manter a responsabilidade sobre o código entregue.
