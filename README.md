# Transparência Social

Sistema web de prestação de contas de projetos sociais: a organização executora preenche relatórios por período e o consultor ou o financiador do projeto avalia, devolve ou aprova.

**Demo:** [transparencia-social-portfolio.vercel.app](https://transparencia-social-portfolio.vercel.app), com dados fictícios. Um login por perfil:

| Perfil | Login |
|---|---|
| Financiador | `investor@teste.com` |
| Organização | `org_admin@teste.com` |
| Consultor | `org_member@teste.com` |

Senha das três contas: `[SENHA DEMO]`

![Painel do financiador](docs/screenshots/painel-financiador.png)

Reprovar ou pedir ajuste exige um motivo, que a organização vê no relatório:

![Modal de reprovação com motivo obrigatório](docs/screenshots/reprovar-com-motivo.png)

**Stack:** Next.js 14 (App Router, Server Actions) · TypeScript · Supabase (Postgres, Auth, Storage, RLS) · Tailwind CSS · xlsx

## Arquitetura e decisões

As escritas passam por Server Actions (`app/actions/`), que usam a camada `services/`, separada por domínio. A permissão é checada em duas camadas: no servidor, o perfil é resolvido pelos vínculos do usuário (`lib/roles.ts`), e no banco as policies de RLS chamam funções SQL como `phi_can_access_project`, para o isolamento entre organizações não depender só do filtro no código. A service role (`lib/supabase/admin.ts`) só entra no cadastro e no aceite de convite, quando o usuário ainda não tem sessão. Organização não se cadastra sozinha: o financiador gera um convite com token de 30 dias e o aceite cria conta, organização e vínculo. O relatório é aprovado pelo consultor do projeto, se houver, ou pelo financiador. O gasto de cada item do orçamento é a soma dos recibos ligados a ele, e o resumo financeiro é uma VIEW (`report_financial_summary`), não uma tabela para manter em sincronia. O PDF sai da impressão do navegador numa página própria (`/print`) e o Excel é gerado com `xlsx` num route handler.

## Como rodar localmente

Precisa de Node.js 18.17 ou mais recente (testado com o 22) e de um projeto no Supabase.

```bash
npm install
```

Copie o `.env.example` para `.env.local` e preencha com as chaves do seu projeto (Supabase > Project Settings > API):

```bash
cp .env.example .env.local
npm run dev     # http://localhost:3000
npm run lint
npm run build
```

No Supabase, em Auth > URL Configuration, cadastre `http://localhost:3000/auth/callback` como Redirect URL. Sem ele, o link de redefinição de senha não funciona.

**Limitação do banco:** as migrations em `supabase/migrations/` partem de um banco que já tem as tabelas base (`organizations`, `projects`, `reports`, `report_templates`, os vínculos de membros, entre outras). O SQL dessas tabelas ainda não está no repositório, então um projeto Supabase vazio não fica pronto só com `supabase db push`. Sem o schema completo, o app sobe e as telas de login e cadastro abrem, mas o painel não funciona.

O `next.config.js` libera imagens só do Storage do projeto Supabase original. Com outro projeto, troque o `hostname` para o logo das organizações aparecer.

## Estado do projeto

Projeto real, feito sob contrato para uma consultoria do terceiro setor. A Fase 1 (perfis, projetos, relatórios e fluxo de aprovação) foi entregue em abril de 2026, e os ajustes da Fase 2 (formulários por tipo de projeto, orçamento, remanejamento, metas e exportação) foram até julho de 2026. Não há testes automatizados.
