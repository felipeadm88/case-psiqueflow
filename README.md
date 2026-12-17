# PsiqueFlow — gestão clínica para psicólogos

[psiqueflow.com.br](https://psiqueflow.com.br) (site) ·
[app.psiqueflow.com.br](https://app.psiqueflow.com.br) (SaaS) ·
app do paciente "Diário do Psique" (PWA + Android)

## O que é

SaaS de gestão clínica para psicólogos autônomos (cadastro exige CRP + UF):
agenda e sessões, prontuário/casos, biblioteca de instrumentos e escalas,
financeiro, comunicação automática com pacientes e um assistente de IA
contextual, o Psichê — com um app separado para o paciente acompanhar o
cuidado fora da sessão.

## Por quê

A clínica típica operava em ferramentas soltas: agenda num app, evolução em
documento, cobrança em planilha e material terapêutico em PDF. E dado clínico
não é dado comum: misturar consultórios não é um bug qualquer, é vazamento.
O PsiqueFlow unifica a operação num lugar só, com o isolamento entre
profissionais garantido pelo banco de dados — não pela disciplina de quem
escreve o código.

## Como

**Isolamento por consultório no banco.** Cada profissional só enxerga os
próprios dados (Row Level Security no Postgres). Existem testes automáticos
dedicados a tentar vazar dados entre contas: se alguém esquecer um filtro no
código, o banco ainda barra.

**Publicar com rede de segurança.** Antes de ir ao ar, checagens automáticas
em cadeia: auditoria de dependências, testes, tipos, lint e build. Depois do
deploy, o sistema confere se a versão no ar é a esperada e varre os logs por
erro grave. Bug corrigido só fecha depois de reproduzir o cenário original
em produção — política escrita, não implícita.

**IA que sugere, profissional que decide.** Cada tarefa de IA tem modelo,
crédito e limite de contexto definidos; a IA resume, prepara e sugere, mas
não escreve direto no dado clínico — anotação de sessão por voz, por
exemplo, vira texto para o psicólogo revisar. Trocar de modelo sem querer
viraria custo ou vazamento de contexto; por isso a troca é visível e
auditável.

**App do paciente separado.** O Diário tem login próprio e só mostra ao
paciente o que o profissional compartilhou, por período e de forma revogável.
O paciente nunca tem acesso ao prontuário.

**Cobrança clara.** Planos Free/Pro/Premium via Stripe (e Google Play Billing
no Android), com uma carteira interna de créditos para os recursos de IA.
Quem chega por indicação de um colega ganha 30 dias de Premium, sem cartão.

## Com o que

- **Web:** Next.js + React + TypeScript + Tailwind, sobre Supabase (Postgres com RLS e migrations versionadas)
- **Pagamentos:** Stripe (checkout/portal) + Google Play Billing; créditos internos de uso
- **Comunicação:** Resend (e-mail), Twilio/Meta (WhatsApp), web-push; jobs via GitHub Actions
- **IA:** roteamento por tarefa, com modelo primário e fallback controlado; RAG isolado por profissional/caso
- **App do paciente:** Firebase, com ponte de identidade server-side; API mobile versionada (`/api/mobile/v1`)
- **Hospedagem e qualidade:** DigitalOcean App Platform; Vitest + Playwright (E2E)

## Resultado

Em produção no site e no SaaS. O uso é medido com Google Analytics 4 somado a
eventos próprios de produto (sem dado clínico): visitas e uso, engajamento,
funil cadastro → ativação → assinatura e coortes de retenção; o custo de IA é
acompanhado por tentativa. Números comerciais (MRR, usuários) não são
divulgados neste case.

## Galeria

| | |
|---|---|
| ![Dashboard](docs/prints/dashboard.png) | ![Pacientes](docs/prints/pacientes.png) |
| ![Ficha do paciente - visão clínica](docs/prints/paciente-ficha.png) | ![Landing - biblioteca terapêutica](docs/prints/landing-biblioteca-terapeutica.png) |
| ![App - baralhos terapêuticos](docs/prints/app-baralhos-terapeuticos.png) | ![Pacientes - biblioteca de formulários](docs/prints/pacientes-biblioteca-formularios.png) |
| ![Pacientes - instrumentos](docs/prints/pacientes-instrumentos.png) | ![Admin - importação de baralhos](docs/prints/admin-baralhos-importacao.png) |

## Outros cases do portfólio

- [Case — NexoFlow](https://github.com/felipeadm88/case-nexoflow) — SaaS de gestão estratégica e de processos (com código aberto neste repo)
- [Case — Diário do Psique](https://github.com/felipeadm88/case-diario-do-psique)
- [Case — Cria Sales Agent](https://github.com/felipeadm88/case-cria-sales-agent)
