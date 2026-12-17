# Case — PsiqueFlow: SaaS de gestão clínica para psicólogos

**Produtos:** [psiqueflow.com.br](https://psiqueflow.com.br) (site) ·
[app.psiqueflow.com.br](https://app.psiqueflow.com.br) (SaaS) · app do paciente
"Diário do Psique" (PWA + Android)

> **Case de portfólio.** O PsiqueFlow é um produto em produção, com código
> proprietário privado. Este repositório documenta o problema, as decisões
> técnicas e os processos de qualidade por trás dele — sem código-fonte, sem
> segredos e sem dados de usuários.

---

## O problema

O psicólogo que atende por conta própria opera a clínica em ferramentas
soltas: agenda em um app, evolução do paciente em documento, cobrança em
planilha e material terapêutico em PDF. Dado clínico é sensível — errar
isolamento entre consultórios não é bug comum, é vazamento. O PsiqueFlow unifica
agenda, prontuário, sessões, instrumentos clínicos, financeiro e engajamento do
paciente em uma plataforma só, com um app separado para o paciente.

## Stack

- **Monorepo** npm workspaces · **Next.js** (App Router) + **React** + TypeScript · Tailwind
- **Supabase (Postgres)** com Row Level Security · migrations SQL versionadas
- **Stripe** (assinaturas, checkout, portal) + **Google Play Billing** (Android) · carteira interna de créditos de uso
- **Firebase Auth** para o app do paciente, com ponte de identidade server-side separada da auth clínica
- **Resend** (e-mail) · **Twilio/Meta** (WhatsApp) · web-push
- **DigitalOcean App Platform** · jobs agendados via **GitHub Actions**
- **Vitest** + **Playwright** (E2E) · Zod/Ajv para validação

## Módulos principais

Agenda com sessões recorrentes e 7 estados · prontuário longitudinal por caso
(individual e de casal) · biblioteca de **instrumentos/escalas** com pontuação
determinística e auditável, reaplicação com histórico e criação de formulário
por IA · registro de sessão por voz (STT + resumo com revisão humana) ·
diário e tarefas de casa para o paciente · financeiro com pacotes de sessões e
saldo pré-pago (expiração FIFO) · **Psichê**: assistente de IA por caso, com
consentimento, RAG isolado e memória clínica determinística (LLM nunca escreve
direto no dado clínico) · programas de indicação e embaixadores.

## Decisões técnicas

1. **Isolamento multi-tenant garantido pelo banco.** RLS por profissional em
   todas as tabelas, com trava de colunas privilegiadas e FK composta de
   tenant. Existem testes dedicados de isolamento cross-tenant — se alguém
   esquecer um filtro no código, o Postgres ainda barra.

2. **Migrations como catálogo versionado, promovido por ambiente.** Cada
   mudança de schema é um arquivo SQL numerado; staging e produção têm
   dry-run/apply próprios e um ledger do que já rodou. O estado do banco é
   sempre auditável e o deploy é reproduzível.

3. **IA com roteamento por tarefa, sem fallback silencioso.** Um registry
   define, para cada tarefa de IA: modelo primário/fallback, política de RAG,
   orçamento de contexto, política de crédito e classificação de privacidade
   (clínico/conteúdo do usuário/técnico). Trocar de modelo por engano viraria
   custo ou vazamento de contexto clínico — então a troca é visível e
   auditável, com edição operacional controlada em painel admin.

4. **Entitlements efetivos, não "tem assinatura = pode tudo".** O acesso é
   derivado da precedência assinatura/trial/legado + carteira de créditos com
   reserva e débito idempotentes. Isso torna billing reconciliável e testável.

5. **App do paciente separado do profissional.** Diário (PWA/Android) com login
   próprio (Firebase), ponte de identidade server-side e compartilhamento
   revogável por período: o paciente só enxerga o que o profissional
   compartilhou. API mobile versionada (`/api/mobile/v1`) com gate de papel.

6. **Eventos de produto como contrato.** Eventos idempotentes, allowlisted e
   sem conteúdo clínico, com versão de contrato — renomear evento é breaking
   change tratado como tal, porque funis, MRR e churn são derivados deles.

## Qualidade e release

Três guards encadeados no processo:

- **integration-guard** — antes/depois de cada mudança: mapeia produtores e
  consumidores do que foi tocado (contratos, eventos, banco) e valida na
  ordem: teste do comportamento → teste do contrato → typecheck → lint → build.
- **release-guard** — prepara o candidato, calcula o delta de migrations e só
  emite `APROVADO PARA PRODUÇÃO` com os gates verificados (incluindo `npm audit`).
- **deploy-guard** — automatizado em três tempos: `predeploy` valida ambiente e
  migrations contra o schema esperado; pós-deploy confere SHA em runtime,
  smoke de infra e varredura de logs. Tem testes próprios.

E2E com **Playwright** (~35 specs: agenda, sessões, instrumentos, financeiro,
onboarding, planos, jogos). Bug corrigido só fecha depois de reproduzir o
cenário original em produção — smoke de deploy não é validação funcional, e o
processo diz isso explicitamente.

## Como o uso é medido

`growth_events` (idempotentes, sem dado clínico) alimentam um contrato de
métricas executivas: funil de ativação, trial→pago, MRR estimado, churn por
snapshots, CAC por origem e custo de IA. Cada métrica carrega status de
qualidade da fonte — **ausência de fonte nunca vira zero sintético** (mesma
regra do case NexoFlow). Observabilidade de IA registra custo real, latência e
fallbacks por tentativa.

## Arquitetura em um parágrafo

Monorepo Next.js + React sobre Supabase (Postgres com RLS por profissional),
migrations SQL promovidas por ambiente com scripts de release próprios; billing
combinando Stripe e Google Play Billing sobre uma camada de entitlements
efetivos e carteira de créditos; comunicação com pacientes automatizada
(e-mail/WhatsApp/push) com jobs via GitHub Actions; IA orquestrada por registry
de tarefas com memória clínica determinística; superfícies separadas para
profissional (web), paciente (PWA/Android) e API mobile versionada — tudo
sob os guards de integração, release e deploy, com E2E Playwright e verificação
pós-deploy por SHA.

## Galeria

| | |
|---|---|
| ![Dashboard](docs/prints/dashboard.png) | ![Pacientes](docs/prints/pacientes.png) |
| ![Landing - biblioteca terapêutica](docs/prints/landing-biblioteca-terapeutica.png) | ![App - baralhos terapêuticos](docs/prints/app-baralhos-terapeuticos.png) |
| ![Pacientes - biblioteca de formulários](docs/prints/pacientes-biblioteca-formularios.png) | ![Pacientes - instrumentos](docs/prints/pacientes-instrumentos.png) |
| ![Admin - importação de baralhos](docs/prints/admin-baralhos-importacao.png) | ![Android - dashboard clínico](docs/prints/android-dashboard-clinico.png) |

## Outros cases do portfólio

- [ScrumBan / NexoFlow](https://github.com/felipeadm88/scrumban) — SaaS de gestão estratégica e de processos (com código aberto neste repo)
- [Case — Diário do Psique](https://github.com/felipeadm88/case-diario-do-psique)
- [Case — Cria Sales Agent](https://github.com/felipeadm88/case-cria-sales-agent)
