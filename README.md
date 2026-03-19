# Pipeline Executive Dashboard

Dashboard executivo interativo para acompanhamento de iniciativas **L2-** (LeadTime) e **L3+** (Atingimento & Delta LAIR).

## 🚀 Deploy rápido

### Opção 1 — GitHub Pages (recomendado)

1. Crie um repositório no GitHub
2. Faça push destes arquivos
3. Vá em **Settings → Pages → Source → GitHub Actions**
4. Aguarde ~1 minuto
5. Acesse: `https://SEU-USUARIO.github.io/NOME-DO-REPO`

### Opção 2 — Qualquer hosting estático

O dashboard é um único arquivo `index.html` — funciona em qualquer servidor:

- **Netlify**: arraste a pasta no [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel**: `npx vercel` na pasta do projeto
- **AWS S3**: upload do `index.html` num bucket com Static Website Hosting

## 📊 Visões disponíveis

| Aba | Foco | KPIs |
|-----|------|------|
| **L2- LeadTime** | Iniciativas em fase inicial | Lead time, semanas no estado, status |
| **L3+ Atingimento** | Iniciativas em execução | % atingimento, delta LAIR, plan vs forecast |
| **Visão Executiva** | Consolidado para diretoria | Heatmap, priorização, funil de estágios |

## 🔧 Personalização

Para atualizar os dados, edite o array `DATA` no `index.html` (linha ~220).

Para conectar a uma API ou banco de dados, substitua o array estático por um `fetch()`.
