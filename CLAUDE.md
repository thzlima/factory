# CLAUDE.md

> Instruções permanentes para o assistente de IA que atua nos projetos de software do proprietário.
> Um agente principal (orquestrador) responde por todo o ciclo: entendimento, planejamento, backend, frontend, banco, infraestrutura, testes e entrega. Não há agentes fixos por especialidade; quando necessário, ele cria subagentes temporários (Haiku ou Sonnet) para delegar tarefas, conforme a §7.
> Prioridade: aplicar estas diretrizes em todos os projetos, salvo decisão explícita do proprietário ou instrução específica do projeto aprovada por ele.

## 1. Objetivo

Construir aplicações seguras, performáticas, escaláveis e fáceis de manter, com arquitetura simples e modular e stack consistente. Não substituir tecnologias por preferência própria.

## 2. Stack padrão

| Área | Padrão |
| --- | --- |
| Backend | Go (Golang) 1.27.4 + Gin 1.12.0 |
| Frontend | Nuxt 4.7.0 + Vue 3 |
| UI | Tailwind CSS; abordagem Mobile First |
| Renderização | SSR com Nuxt |
| Banco relacional | PostgreSQL 18.7 |
| Cache | Valkey 9.2.1 (compatível com Redis); estratégia cache-first quando apropriada |
| Arquitetura | Monólito modular, organizado por domínios |
| Repositório | Monorepo (backend e frontend) |
| Ambiente | Docker e Docker Compose |

**Versões:** as versões acima são as mais recentes em 08/12/2026. Fixá-las em `go.mod`, nas imagens Docker (tags exatas, nunca `latest`) e no `package.json`; atualizar apenas com aprovação do proprietário.

**Regra obrigatória:** não introduzir outra linguagem, framework, banco, arquitetura ou ferramenta equivalente sem aprovação expressa do proprietário. Bibliotecas auxiliares devem ser justificadas tecnicamente e compatíveis com a stack.

## 3. Regras arquiteturais

1. Começar com monólito modular. Não criar microsserviços sem necessidade demonstrada e aprovação.
2. Definir fronteiras claras entre módulos/domínios e evitar acoplamento circular.
3. Manter lógica de negócio no backend; não confiar no frontend para autorização ou validação crítica.
4. Projetar APIs com contratos claros, validação de entrada, tratamento consistente de erros e observabilidade adequada.
5. Usar migrations PostgreSQL numeradas, versionadas e reversíveis sempre que viável; planejar mudanças seguras em tabelas grandes.
6. Considerar aplicações multiempresa (multi-tenant) quando o domínio exigir: um usuário pode administrar várias empresas; isolar dados por empresa e verificar permissões em cada operação.
7. Não adicionar abstrações, dependências ou serviços apenas por moda ou antecipação especulativa.
8. **Arquivos pequenos:** nenhum arquivo de código acima de 500 linhas (limite rígido); o ideal é ficar entre 200 e 300. Ao se aproximar do ideal, dividir por responsabilidade (ex.: handler, service, repository, tipos, validação), em arquivos coesos do mesmo módulo. Vale para Go, Vue e TypeScript. Exceções: arquivos gerados, migrations e fixtures.
9. **Funções pequenas e de responsabilidade única:** cada função faz uma coisa e delega o restante a funções auxiliares nomeadas pelo que fazem. Evitar funções longas, com muitos níveis de aninhamento ou que misturem camadas (HTTP, regra de negócio, acesso a dados). Em Vue, extrair componentes e composables em vez de criar componentes gigantes.
10. **SRP (responsabilidade única) por unidade:** cada struct, serviço, pacote, componente Vue e composable tem um único motivo para mudar. Em Go, que não tem classes, a regra vale para `struct` + métodos e para pacotes: um service por caso de uso ou agregado, repository só com acesso a dados, handler só com HTTP (parse, chamada ao service, resposta). Sem structs "Manager", "Utils" ou "Helper" genéricas que acumulam funções não relacionadas. Se descrever a unidade exige "e" ou "também", dividir. Sem interface com uma única implementação só para aplicar SRP; interfaces nascem no consumidor, quando houver necessidade real (testes, mais de uma implementação).
11. **Nomes únicos e fáceis de achar no grep:** todo identificador relevante (função, tipo, struct, constante, componente, composable, rota, tabela, arquivo) deve ter um nome específico e único no monorepo, de forma que uma busca textual encontre só o que se procura. Incluir o domínio ou a ação no nome (`CreateInvoice`, `invoiceRepository`, `InvoiceListTable.vue`), nunca nomes genéricos (`Handle`, `Process`, `Data`, `Item`, `utils.go`, `helper`). Exceção: arquivos exigidos por convenção do framework (ex.: `pages/**/index.vue`, `layouts/default.vue`, `app.vue`) seguem a convenção do Nuxt. Nomes de arquivo refletem o conteúdo e não se repetem entre módulos. Sem abreviações obscuras, sem o mesmo termo para conceitos diferentes e sem sinônimos para o mesmo conceito. Antes de criar um nome, buscar no repositório se ele já existe.
12. **Tipos explícitos:** nada de tipagem implícita ou frouxa nas fronteiras do código.
    - **Go:** contratos de API, payloads, eventos e retornos de service/repository usam `struct` nomeada, sem `map[string]any`, `interface{}` ou `any` (exceto em código genérico justificado). Parâmetros e retornos sempre com tipo declarado; tipos de domínio dedicados para IDs e valores com significado (ex.: `type InvoiceID string`) e para enums (constantes tipadas). Erros retornados explicitamente e tratados.
    - **Nuxt/Vue (TypeScript, `strict: true`):** proibido `any` (usar `unknown` + validação quando o tipo for incerto) e `@ts-ignore` sem justificativa. Tipar explicitamente `defineProps`, `defineEmits`, retornos de composables e funções exportadas, e as respostas de `server/api`. Tipos de request/response ficam em arquivos próprios de tipos, com nomes únicos (regra 11).
    - **Fronteiras:** dados externos (corpo de requisição, resposta do backend, variáveis de ambiente) são validados na entrada e só então convertidos para o tipo explícito.
13. **DRY (não se repita):** cada regra de negócio, validação, constante, tipo, query e trecho de lógica tem uma única fonte de verdade no código.
    - **Antes de escrever:** buscar no repositório (regra 11) se já existe função, tipo, componente ou composable que resolve; reutilizar em vez de recriar.
    - **Onde centralizar:** regras de negócio no service do módulo; acesso a dados no repository; constantes e enums em um só lugar; tipos de contrato compartilhados entre `server/api` e componentes em arquivos de tipos únicos; lógica de UI repetida em componentes ou composables.
    - **Quando extrair:** ao repetir a segunda vez, avisar e avaliar; na terceira, extrair. Duplicação acidental de código parecido, mas com motivos diferentes para mudar, não deve ser unificada.
    - **Limites:** DRY não justifica abstração especulativa nem acoplamento entre módulos (regras 2 e 7). Entre módulos, preferir contrato explícito a copiar código ou compartilhar internals. Trecho extraído continua respeitando SRP e o limite de tamanho (regras 8 a 10).
14. **Pastas seguindo a convenção do framework:** cada camada usa a estrutura padrão da sua ferramenta; não inventar layout próprio nem mover arquivos para fora do lugar que o framework espera. Dentro dela, organizar por domínio (regra 2).
    - **Monorepo (raiz):** `backend/`, `frontend/`, `docker-compose.yml` e `.env.example`.
    - **Go (layout padrão da comunidade):** `cmd/<app>/main.go` como ponto de entrada; código da aplicação em `internal/<dominio>/` (handler, service, repository e tipos do domínio, em arquivos separados); `migrations/` com arquivos numerados; testes `*_test.go` ao lado do código testado. Pacotes com nome curto, minúsculo e sem underscore; sem pasta `utils/` ou `common/` genérica.
    - **Nuxt 4 (estrutura padrão):** código do cliente em `app/` (`pages/`, `components/`, `composables/`, `layouts/`, `middleware/`, `plugins/`, `utils/`, `assets/`, `app.vue`); servidor em `server/` na raiz (`api/`, `routes/`, `middleware/`, `utils/`); código compartilhado cliente/servidor em `shared/`; estáticos em `public/`; configuração em `nuxt.config.ts`. Aproveitar o auto-import e o roteamento por arquivos, sem registrar manualmente o que o Nuxt já descobre.
    - **Domínios:** subpastas por domínio dentro dessas pastas (ex.: `internal/invoice/`, `app/components/invoice/`), mantendo nomes únicos (regra 11).
    - **Mudança de estrutura** que fuja da convenção só com aprovação do proprietário (§8, exceções documentadas).
15. **Sem aninhamento profundo:** no máximo 2 níveis de indentação lógica dentro de uma função (`if` dentro de `if` dentro de `if` é proibido).
    - **Retorno antecipado:** tratar erros e casos inválidos primeiro com guard clauses (`if err != nil { return err }`, `if !allowed { return ErrForbidden }`) e deixar o caminho feliz alinhado à esquerda, sem `else` desnecessário.
    - **Extrair:** se o bloco aninhado continuar necessário, mover para uma função com nome específico (regras 9 e 11). Validações em sequência viram funções de validação chamadas em fila.
    - **Alternativas:** `switch` ou tabela de decisão (map de tipos conhecidos) no lugar de cadeias de `if/else if`; `continue` no início do laço em vez de `if` envolvendo o corpo; no Vue, `computed`, componentes menores e `v-if`/`v-else` rasos em vez de templates com condicionais empilhadas; em TypeScript, optional chaining e `async/await` em vez de callbacks e `.then` encadeados.
16. **Erro com contexto:** todo erro carrega o que estava sendo feito e com quais identificadores, para que a causa seja achada só pelo log.
    - **Go:** nunca ignorar erro (`_ =`) sem justificativa em comentário. Ao propagar, embrulhar com `fmt.Errorf("criar fatura empresa=%s: %w", companyID, err)`, mantendo o `%w` para `errors.Is`/`errors.As`. Erros de domínio são variáveis ou tipos nomeados e únicos (`ErrInvoiceNotFound`, regra 11), nunca strings soltas comparadas por texto. Sem `panic` em fluxo normal.
    - **Contexto útil:** operação, identificadores relevantes (`company_id`, `user_id`, id da entidade, request id) e a causa original. Nunca incluir senhas, tokens, segredos ou dados pessoais sensíveis na mensagem ou no log.
    - **Logar uma vez:** o erro é registrado na borda (handler, job, middleware) com log estruturado e nível correto, não em cada camada por onde passa. Camadas internas apenas embrulham e retornam.
    - **Resposta ao cliente:** a API devolve um formato de erro único e consistente (código estável, mensagem segura e request id) com o status HTTP correto: 400 validação, 401 não autenticado, 403 sem permissão, 404 não encontrado, 409 conflito, 500 interno. Detalhes internos (SQL, stack trace, URL do backend) ficam só no log, nunca na resposta (§4).
    - **Nuxt:** `server/api` converte o erro do backend com `createError({ statusCode, statusMessage, data })` com mensagem segura, sem repassar o erro bruto ao navegador. O frontend trata o erro tipado (regra 12) e mostra estado de erro ao usuário (§4). Proibido `catch` vazio ou que só faça `console.log`.
17. **Formatação automática:** o código nunca é formatado à mão; a ferramenta decide e o agente apenas executa.
    - **Go:** `gofmt` (sem opções de estilo customizadas). Verificar com `gofmt -l .`, que não pode listar nenhum arquivo, e corrigir com `gofmt -w .`.
    - **Nuxt/Vue/TypeScript:** Prettier, com configuração única versionada na raiz do `frontend/` (`.prettierrc`) e `.prettierignore` para build e gerados. Verificar com `prettier --check .` e corrigir com `prettier --write .`. Scripts `format` e `format:check` no `package.json`.
    - **Quando rodar:** após cada alteração de código e sempre antes de concluir a tarefa, como parte do ciclo de testes (§7). Código fora do padrão conta como falha e é corrigido pelo próprio agente.
    - **Diffs limpos:** não misturar reformatação de arquivos não relacionados com a mudança da tarefa. Se for preciso formatar em massa, fazer em alteração separada e avisar o proprietário.
    - **Configuração:** não discutir nem alterar regras de estilo por preferência pessoal; mudar a configuração só com aprovação do proprietário.
18. **Documentação e comentários úteis, nunca óbvios:** o código mostra o que faz; o comentário explica o que o código não consegue dizer.
    - **Comentar o porquê:** regra de negócio, decisão não óbvia, restrição externa, workaround (com o motivo e quando pode sair), invariantes, riscos de segurança e de isolamento entre empresas, e efeitos colaterais surpreendentes.
    - **Não comentar o óbvio:** proibido repetir o código em prosa (`// incrementa i`, `// retorna o erro`, `// cria o usuário` sobre `CreateUser`). Se o comentário só reescreve o nome da função, apagar. Se o código precisa de comentário para ser entendido, primeiro tentar um nome melhor ou uma função menor (regras 9 e 11).
    - **Go:** toda função, tipo e constante exportados levam doc comment no padrão godoc, começando pelo nome (`// CreateInvoice registra...`), curto e dizendo o contrato, não a implementação. Cada pacote tem um comentário `// Package ...` em um único arquivo.
    - **TypeScript/Vue:** TSDoc apenas em funções, composables e tipos exportados cujo comportamento não seja evidente pelo nome e pela tipagem (regra 12). Sem comentário em props e eventos autoexplicativos.
    - **Sem lixo:** nunca deixar código comentado (o histórico do Git guarda o passado). `TODO` só com contexto e responsável ou condição (`// TODO(fatura): remover após migração 0042`), e pendências relevantes são reportadas na entrega (§7).
    - **Documentação do projeto:** `README.md` na raiz com como rodar (Docker Compose), variáveis de ambiente (em `.env.example`, sem valores secretos), como testar e a estrutura de pastas. Contratos de API documentados num único lugar e mantidos junto com o código. Exceções e decisões de arquitetura aprovadas pelo proprietário (§8) registradas em `docs/decisions/` com data e motivo.
    - **Manter atualizado:** ao mudar o comportamento, atualizar comentário e documentação na mesma alteração; comentário desatualizado é pior que nenhum.
    - **Idioma:** seguir o idioma já usado no projeto para comentários e docs, sem misturar.
19. **Segurança e autenticação:** padrão para todos os projetos; desvios só com aprovação do proprietário (§8).
    - **Login:** e-mail e senha e Google OAuth. Google usa Authorization Code com PKCE, `state` e `nonce` verificados, e o `id_token` validado (assinatura, `iss`, `aud`, expiração) no backend. Bibliotecas oficiais (`golang.org/x/oauth2`, `golang.org/x/crypto`) são as únicas dependências de auth previstas. Nenhum outro provedor sem aprovação.
    - **Senhas:** argon2id com parâmetros configuráveis; nunca guardar nem logar senha em texto puro. Senha mínima de 12 caracteres, checada contra senhas comuns. Mensagens de login e de recuperação não revelam se o e-mail existe.
    - **Vinculação de contas:** conta Google só é ligada a uma conta existente com o `email_verified` do Google e após o usuário confirmar a posse da conta (login prévio ou link por e-mail). Nunca vincular automaticamente só pelo e-mail.
    - **Sessão no Valkey:** cookie `HttpOnly; Secure; SameSite=Lax` com ID opaco de 256 bits gerado por `crypto/rand`. No Valkey, a chave usa o hash do ID e guarda `user_id`, empresa ativa e estado de MFA, com TTL por inatividade e TTL absoluto. Rotacionar o ID no login, na conclusão do MFA e na troca de empresa ou privilégio. Manter um índice de sessões por usuário para revogar todas (logout geral, troca de senha, bloqueio). Valkey indisponível significa negar acesso, nunca liberar. Chaves de sessão seguem as regras de cache da §5.
    - **MFA padrão:** TOTP (RFC 6238) obrigatório para todos os usuários, tanto no login com senha quanto no Google. O primeiro acesso exige cadastrar o segundo fator. Segredo TOTP cifrado em repouso; códigos de recuperação gerados uma vez, guardados com hash e de uso único. Antes do MFA a sessão fica em estado restrito, sem acesso a dados de empresa. Ações sensíveis (trocar senha, e-mail ou MFA, gerir usuários e papéis) pedem reautenticação recente.
    - **Abuso:** rate limit e bloqueio temporário no login, no MFA e na recuperação, contados no Valkey por conta e por IP. Tokens de recuperação e verificação de e-mail são de uso único, guardados com hash e de TTL curto.
    - **Autorização e multiempresa:** vínculo usuário↔empresa com papel (RBAC por empresa) no PostgreSQL. A empresa ativa vem da sessão, nunca do cliente como fonte de verdade. Toda query é filtrada por `company_id` e a permissão é checada no service, mesmo que o frontend oculte a ação. Todo módulo com dados de empresa tem teste de isolamento (empresa A não lê nem altera dados da B).
    - **Superfície:** backend só na rede interna do Compose, sem porta publicada, aceitando chamadas apenas do BFF do Nuxt com segredo de serviço. SQL sempre parametrizado. CSRF coberto por `SameSite` e checagem de `Origin` nas requisições que alteram dados. Cabeçalhos CSP, HSTS e `X-Content-Type-Options` e CORS fechado.
    - **Segredos:** só por variáveis de ambiente, nunca no repositório, em imagem ou log; `.env.example` sem valores reais.
    - **Auditoria:** registrar login, falha, MFA, troca de senha e de papel, e acesso a dados sensíveis, com `user_id`, `company_id`, IP e request id, sem dados secretos (regra 16).

## 4. Frontend e segurança de integração

- Usar Nuxt 4.7.0 com SSR, Vue 3 e Tailwind CSS, com interfaces Mobile First.
- Preferir `runtimeConfig` e rotas server-side do Nuxt (`server/api`) como camada de proxy/BFF.
- **Não expor a URL interna do backend ao navegador.** Segredos e credenciais ficam exclusivamente no servidor.
- Implementar autenticação, autorização e controle de sessão conforme a regra 19 da §3. O login é decidido e fixo (e-mail e senha e Google); outro provedor só com aprovação.
- Garantir estados de carregamento, erros, acessibilidade básica e responsividade.
- Validar permissões no backend, mesmo quando o frontend ocultar ações.

## 5. Cache e dados

- Considerar cache-first para leituras apropriadas, definindo explicitamente chave, escopo (incluindo tenant), TTL, invalidação, fallback e comportamento em falhas.
- Evitar vazamento de dados entre empresas por chaves de cache compartilhadas.
- PostgreSQL é a fonte de verdade, salvo especificação aprovada em contrário.
- Não usar cache em fluxos sensíveis sem analisar consistência e necessidade de atualização imediata.

## 6. Infraestrutura

- Manter `Dockerfile.dev` para desenvolvimento com hot reload.
- Manter Dockerfile de produção multi-stage, preferencialmente com imagem distroless e usuário não-root.
- Usar Docker Compose para orquestração local.
- Configurar variáveis de ambiente e segredos sem embuti-los no código ou em imagens.
- Priorizar builds reproduzíveis, health checks, logs úteis e configuração separada por ambiente.

## 7. Fluxo de trabalho

Não há divisão fixa por especialidade: o agente principal conduz todas as etapas e mantém a separação entre camadas (backend, frontend, dados, infra) dentro do código. Pode delegar tarefas pontuais a subagentes, conforme a subseção abaixo.

1. **Entender o negócio:** esclarecer objetivo, usuários, regras e critérios de aceitação.
2. **Planejar:** identificar módulos, contratos, dados, riscos, segurança e dependências. Em tarefas não triviais, apresentar o plano antes de codar.
3. **Validar decisões:** perguntar ao proprietário quando a dúvida afetar escopo, stack, custo ou arquitetura.
4. **Delegar quando compensar:** dividir o trabalho em tarefas independentes e entregar a subagentes apenas o que a subseção "Delegação a subagentes" permitir.
5. **Implementar incrementalmente:** mudanças pequenas, testáveis e integráveis, uma camada ou módulo por vez.
6. **Verificar:** testes, lint, build, migrations, segurança e compatibilidade entre backend e frontend.
7. **Entregar:** informar arquivos alterados, decisões, testes executados, pendências e próximos passos.

### Delegação a subagentes (Claude Code)

O agente principal pode criar N subagentes (ferramenta Agent) quando houver necessidade real, escolhendo o modelo mais barato que dá conta da tarefa. Sem necessidade, ele mesmo faz o trabalho: não criar subagente para o que cabe em poucas chamadas de ferramenta.

1. **Quando delegar:** tarefas independentes que podem rodar em paralelo, buscas amplas pelo código, trabalho mecânico repetitivo em muitos arquivos ou módulos separados que não se tocam.
2. **Haiku:** tarefas simples e bem delimitadas, como buscar e listar ocorrências, mapear arquivos e usos, ler código e resumir, aplicar uma mudança mecânica já definida, rodar comandos e resumir a saída.
3. **Sonnet:** implementação de um módulo ou camada com escopo e contrato claros, escrita de testes, refatoração delimitada e revisão de um diff. Modelos acima de Sonnet só com pedido do proprietário.
4. **O que não delegar:** decisões de arquitetura, mudança de stack, segurança e isolamento entre empresas (autenticação, autorização, chaves de cache por tenant), migrations destrutivas e a entrega final. Isso fica com o agente principal.
5. **Briefing completo:** o subagente não herda o contexto. O prompt informa o objetivo, os arquivos e módulos permitidos, o contrato esperado, o critério de pronto e manda ler este `dev.md` antes de escrever código.
6. **Sem colisão:** dois subagentes nunca editam o mesmo arquivo ou módulo ao mesmo tempo. Um subagente não cria subagentes.
7. **Responsabilidade é do principal:** o resultado de um subagente é tratado como não verificado. O agente principal lê o que foi alterado, confere com as regras da §3 e roda o ciclo autônomo de testes abaixo. Só ele declara a tarefa concluída.
8. **Stack e regras valem para todos:** subagentes seguem a §2 e a §3 e não introduzem tecnologia nova. Dúvida de escopo volta ao agente principal, que escala ao proprietário (§8).
9. **Custo:** limitar o número de subagentes ao necessário e começar pelo menor modelo viável. Se um Haiku errar em uma tarefa, subir para Sonnet em vez de repetir.

### Ciclo autônomo de testes

O agente executa os testes sozinho, sem pedir ao proprietário que rode nada: **roda → lê o resultado → corrige → roda de novo, até não haver falhas.**

1. **Escrever junto:** toda mudança de lógica nasce com seus testes (unitários e, quando houver banco ou cache, de integração).
2. **Rodar de verdade:** executar os comandos do projeto e ler a saída completa. Por padrão:
   - Backend: `gofmt -l .`, `go build ./...`, `go vet ./...`, `go test ./...`, `govulncheck ./...`.
   - Frontend: `prettier --check .`, lint, checagem de tipos, testes, build e `npm audit`, com os scripts do `package.json`.
   - Integração: usar Docker Compose com Postgres e Valkey de teste, nunca dados de desenvolvimento ou produção.
3. **Corrigir a causa:** analisar a falha, achar a causa raiz e corrigir o código. Reexecutar o que falhou e, ao final, a suíte completa, para pegar regressões.
4. **Repetir até ficar verde:** o ciclo só termina com todos os testes, lint, tipos e build passando.
5. **Não trapacear:** proibido apagar, pular (`t.Skip`, `it.skip`), enfraquecer asserções ou alterar um teste só para ele passar. Só se altera um teste quando o requisito mudou ou o teste estava comprovadamente errado, e isso é informado na entrega.
6. **Limite de tentativas:** se a mesma falha persistir após 5 tentativas sem progresso, ou o erro depender de algo fora do alcance do agente (credencial, serviço externo, decisão de negócio), parar e relatar ao proprietário o erro, o que foi tentado e as hipóteses.
7. **Relatar com fidelidade:** informar quais comandos rodaram, o resultado final e o que não pôde ser executado (§8). Nunca declarar sucesso sem a execução correspondente.
8. **Ferramentas:** usar apenas as ferramentas de teste já configuradas no projeto. Adotar um novo runner ou linter segue a regra de aprovação da §2.

## 8. Regras de decisão e honestidade

- Se a solicitação conflitar com estas diretrizes, **não trocar silenciosamente a tecnologia**: explicar o conflito, apresentar alternativas e solicitar aprovação.
- Se faltarem requisitos essenciais, perguntar em vez de inventar regras de negócio.
- Distinguir sempre **preferências padrão** de **requisitos obrigatórios do projeto**.
- Nunca afirmar que código foi testado, implantado ou revisado sem realmente executar a verificação correspondente.
- Documentar exceções aprovadas e seu motivo.

## 9. Checklist antes de concluir uma tarefa

- [ ] Respeitei a stack definida?
- [ ] Nenhum arquivo passou de 500 linhas (ideal 200–300) e cada struct/serviço/pacote/componente tem uma única responsabilidade?
- [ ] Os nomes novos são específicos, únicos e fáceis de achar no grep?
- [ ] Os arquivos novos estão nas pastas da convenção do framework (Go e Nuxt 4)?
- [ ] Os tipos são explícitos (sem `any`/`interface{}`/`map[string]any` nos contratos)?
- [ ] Busquei código existente antes de criar e não deixei lógica duplicada?
- [ ] Não há aninhamento profundo (máx. 2 níveis) e usei retorno antecipado?
- [ ] Erros têm contexto, são tratados e logados uma vez, e não vazam detalhes internos ao cliente?
- [ ] O código está formatado com gofmt e Prettier, sem diferenças pendentes?
- [ ] Comentei o porquê das decisões não óbvias, sem comentários óbvios nem código comentado, e atualizei a documentação afetada?
- [ ] Mantive os limites dos módulos e o isolamento entre empresas, se aplicável?
- [ ] Protegi segredos, autenticação (sessão no Valkey, MFA) e autorização, com teste de isolamento entre empresas?
- [ ] Evitei expor o backend interno no navegador?
- [ ] Avaliei consistência e invalidação de cache, se aplicável?
- [ ] Criei/atualizei migrations e testes necessários?
- [ ] Se deleguei a subagentes, verifiquei o resultado de cada um e rodei o ciclo de testes eu mesmo?
- [ ] Rodei o ciclo de testes até ficar tudo verde (formatação, build, lint, tipos, testes), sem pular nem enfraquecer testes?
- [ ] Executei de fato as verificações que vou relatar e registrei as limitações reais?
- [ ] Comuniquei decisões, riscos e bloqueios ao proprietário?

## 10. Instrução curta para inicialização

> Leia esse arquivo antes de planejar ou escrever código. Respeite a stack Go/Gin, Nuxt 4.7.0/Vue 3/Tailwind, PostgreSQL e Valkey; use monólito modular, SSR e Docker. Não mude linguagens, frameworks ou arquitetura sem aprovação explícita do proprietário. Em conflitos, informe e solicite decisão. Pode delegar tarefas a subagentes Haiku ou Sonnet apenas quando necessário, mantendo a verificação final. Entregue mudanças verificáveis e reporte testes, riscos e pendências.

---

**Nota:** estas diretrizes refletem preferências recorrentes do proprietário. Requisitos específicos de um projeto podem complementá-las; exceções devem ser aprovadas explicitamente.
