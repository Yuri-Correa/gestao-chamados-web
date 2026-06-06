# Gestão de Chamados — Web

SPA **React 18 + TypeScript + Vite** para abertura e gestão de chamados técnicos.

| Repo | Papel |
|------|-------|
| [gestao-chamados-api](https://github.com/Yuri-Correa/gestao-chamados-api) | Backend |
| **gestao-chamados-web** (este) | Frontend |
| [gestao-chamados-infra](https://github.com/Yuri-Correa/gestao-chamados-infra) | Docker Compose |

## Desenvolvimento

```powershell
npm install
npm run dev
```

App: http://localhost:5173 (proxy para API em `:5000`)

## Testes

```powershell
npm test
```

## Build produção

```powershell
npm run build
```

## Docker

Imagem nginx servindo `dist/`. Orquestração via [gestao-chamados-infra](https://github.com/Yuri-Correa/gestao-chamados-infra).

**Login demo:** `admin.completo@demo.local` / `Demo@123`
