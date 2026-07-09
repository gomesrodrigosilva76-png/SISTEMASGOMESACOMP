# Agenda Multiempresa — protótipo organizado

Este é o mesmo protótipo funcional de antes, só que agora dividido em arquivos por
responsabilidade, como um projeto React normal (Vite), em vez de tudo num arquivo só.

## Como rodar

```bash
npm install
npm run dev
```

Abre em `http://localhost:5173`.

> Lembrete: isso continua sendo o **protótipo** (dados guardados no navegador,
> sem senha criptografada, sem backend). Serve para visualizar telas e fluxos —
> não para uso real com dados de clientes. Veja `especificacao-sistema-agenda-rede.md`
> para os requisitos completos da versão real.

## Estrutura

```
src/
  utils/          funções puras (datas, formatação, cálculos de meta/pontuação/financeiro)
  data/           modelo de dados e normalização (dataModel.js)
  styles/         CSS-in-JS compartilhado (fontStyle.js)
  components/
    auth/         tela de login
    layout/       barra lateral (Sidebar)
    agenda/       agenda mensal, modal de novo compromisso, impressão/PDF da agenda
    access/       gerenciar acessos, editor de perfil
    clients/      detalhe do cliente, faturamento, atividades, unidades, contrato
    sales/        funcionários/vendedores, calendário de vendas, metas
    pontuacao/    sistema de pontuação e calendário de pontos
    network/      painel da rede e alertas
    financeiro/   dashboard financeiro, contas a pagar/receber, faturamento
    manager/      portal do gerente de unidade
    prospects/    possíveis clientes
    feedback/     envio e caixa de feedback
    charts/       gráficos em SVG puro (sem biblioteca externa)
    shared/       avatar, ranking, modal de relatório (PDF/Word)
  App.jsx         componente raiz — junta tudo e decide o que mostrar
  main.jsx        ponto de entrada (monta o App no HTML)
```

## Próximo passo

Isso aqui é só a organização de código. Para virar um sistema real (que várias
pessoas possam usar com segurança), o Claude Code precisa construir por cima disso:
banco de dados, autenticação com senha criptografada e permissões aplicadas no
servidor — tudo detalhado em `especificacao-sistema-agenda-rede.md`.
