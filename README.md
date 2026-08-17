# PIZZA GESTÃO — Next.js

Dashboard financeiro para pizzarias, migrado do mockup HTML/Tailwind para **Next.js 14 (App Router) + TypeScript + Tailwind CSS**.

## Rodando o projeto

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000).

## Páginas implementadas

- `/` — Dashboard (Visão Geral Financeira): KPIs, gráfico de desempenho (recharts) e despesas por categoria.
- `/despesas` — Despesas: KPIs + tabela de lançamentos com status (Pago/Pendente/Vencido) e paginação.
- `/fluxo-de-caixa` — Fluxo de Caixa: KPIs + tabela de movimentações com busca e paginação.

Os demais itens do menu (Vendas, Contas a Pagar, Contas a Receber, Produtos, Custos, Relatórios, Metas) ainda são links inertes (`href="#"`) — crie as rotas em `app/<rota>/page.tsx` seguindo o mesmo padrão das páginas existentes.

## Estrutura

```
app/
  layout.tsx          # layout raiz (fontes + Sidebar)
  globals.css
  page.tsx             # Dashboard
  despesas/page.tsx
  fluxo-de-caixa/page.tsx
components/
  layout/              # Sidebar, Topbar
  ui/                  # KpiCard, StatusBadge, CategoryTag, Pagination, Avatar
  dashboard/           # PerformanceChart, ExpensesByCategoryCard, PeriodToggle, TrendBadge
  despesas/            # ExpensesTable
  fluxo-de-caixa/      # CashFlowTable
lib/
  nav.ts               # itens do menu lateral
  types.ts             # tipos do domínio
  mock-data.ts         # dados de exemplo (troque por chamadas de API)
  format.ts            # formatação de moeda BRL
```

## Design system

Tokens (cores, tipografia, raios, espaçamentos) centralizados em `tailwind.config.ts`, extraídos do `DESIGN.md` / `code.html` originais. Ícones via [Material Symbols Outlined](https://fonts.google.com/icons) carregados no `app/layout.tsx`. Fonte: Inter, via `next/font/google`.

## Próximos passos sugeridos

- Trocar `lib/mock-data.ts` por chamadas reais à sua API (ex: sua futura API Spring Boot).
- Implementar as páginas restantes do menu.
- Adicionar autenticação e estado do usuário logado (hoje o avatar é fixo em "Pizzaria Bella Ciao").
