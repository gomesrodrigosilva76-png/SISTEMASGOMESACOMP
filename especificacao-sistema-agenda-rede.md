# Especificação — Sistema de Gestão da Rede de Consultoria

> Este documento descreve, de forma completa, o sistema construído em protótipo (arquivo `agenda-multiempresa.jsx`, anexo como referência funcional). Ele serve como especificação para reconstrução como aplicação real: banco de dados, autenticação segura, hospedagem própria e domínio próprio — sem qualquer vínculo com o Claude.

---

## 1. Visão geral

Sistema para uma consultoria que atende múltiplas empresas-cliente, cada uma podendo ter várias unidades/filiais. O sistema cobre: agenda compartilhada, gestão de clientes, controle de vendas e metas, pontuação de equipe, financeiro completo, relatórios e um canal de feedback anônimo.

**Princípio central:** nenhum dado é lançado duas vezes. Tudo que é lançado no nível mais granular (venda diária de um vendedor, hora de uma atividade) soma automaticamente para os níveis acima (unidade → empresa → rede).

---

## 2. Perfis de acesso (papéis)

| Papel | Quem é | Acesso |
|---|---|---|
| **Diretor** | O dono da consultoria (1 usuário) | Acesso total a tudo, sem exceção |
| **Colaborador da consultoria** | Equipe interna do diretor (quantidade **ilimitada**) | Sua própria agenda pessoal + o que a agenda da empresa marcar para ele; pode registrar horas em atividades de clientes; envia feedback ao diretor |
| **Cliente** | Uma das 20 empresas atendidas | Vê e edita apenas os próprios dados (agenda, faturamento, atividades, vendas/metas, unidades); pode lançar pontuação da própria equipe de vendedores; envia feedback |
| **Gerente de unidade** | Responsável por uma filial/unidade de um cliente | Vê e edita apenas a própria unidade (vendas/metas, pontuação da equipe, faturamento, atividades, nota mensal); envia feedback |
| **Vendedor** | Funcionário de vendas de um cliente ou unidade | Lança apenas suas próprias vendas diárias; visualiza (sem editar) sua pontuação e o ranking da equipe; envia feedback |

Todo login deve ser feito por **usuário + senha individuais**, com um seletor de "quem é você" pesquisável por nome (a lista pode ter centenas de perfis: diretor, colaboradores, 20 clientes, gerentes de cada unidade, vendedores de cada empresa/unidade).

**Importante para a reconstrução:** senhas devem ser armazenadas com hash (bcrypt ou equivalente) e autenticação real (sessão/JWT), nunca em texto puro como no protótipo.

---

## 3. Modelo de dados (entidades principais)

### Diretor
- nome, senha, foto, frase de status

### Colaborador (equipe da consultoria — **ilimitado**)
- id, nome, senha, foto, status, ativo (bool — permite "desativar" sem apagar histórico)

### Cliente (empresa atendida — 20 fixos, mas pode virar ilimitado se desejado)
- dados de acesso: nome, senha, foto, status, ativo
- `revenue`: faturamento mensal manual, por chave `AAAA-MM`
- `activities[]`: atividades de consultoria — título, data, hora início, hora fim, status (`done` / `now` / `longterm`), observações, responsável (colaborador da consultoria)
- `metaMensal`, `metaDiaria`, `metaSemanal`: metas de vendas da empresa (preenchidas manualmente, comparadas com a soma das vendas dos vendedores)
- `funcionarios[]`: vendedores diretamente ligados à empresa (ver entidade **Vendedor**)
- `units[]`: unidades/filiais (máx. configurável, hoje 8 por cliente)
- `contractStart`, `contractEnd`, `paymentDate`: dados de contrato
- `paymentDay1`, `paymentDay2`: dois dias de vencimento mensal
- `payments{}`: status de pagamento por mês (`pago`/`pendente`, valor, data)
- `profiles[]`: perfis de social media produzidos (data, nome da pessoa, observações)

### Unidade (dentro de um cliente)
- nome, gerente (nome, login próprio: senha, foto, status)
- mesmos campos de metas/vendas/atividades/faturamento/nota mensal que o cliente
- `monthlyNotes{}`: nota de avaliação mensal por `AAAA-MM`

### Vendedor (dentro de cliente ou unidade)
- id, nome, senha (login próprio), dias da semana que trabalha
- `metaMensal`: meta de vendas
- `sales{}`: valor vendido por dia (`AAAA-MM-DD` → número)
- `pontos[]`: pontuação diária — data, valor (+/-), motivo (só superiores lançam)

### Evento de agenda
- escopo: `company` (agenda da empresa/consultoria) ou `personal`
- data, hora início, hora fim, título, descrição
- `taggedIds[]`: colaboradores marcados (aparece automaticamente na agenda deles)
- `taggedClientIds[]`: clientes marcados (idem)

### Financeiro (só o diretor vê)
- `contasPagar[]` / `contasReceber[]`: descrição, vencimento, valor, pago/recebido (bool), data de pagamento/recebimento, categoria
- `lancamentos[]`: entradas/saídas manuais de caixa
- `metaFaturamentoFuturo`: meta de faturamento da própria consultoria

### Outras entidades
- `prospects[]`: possíveis clientes (lista ilimitada) — nome, contato, data de visita, observações
- `feedbackMessages[]`: mensagens de clima organizacional — data, mensagem, tipo (elogio/sugestão/crítica), anônimo (bool), autor (se não anônimo), empresa/unidade referenciada
- `networkMetaMensal{}`: meta de vendas da rede inteira, por mês

---

## 4. Regras de negócio e cálculos automáticos

- **Meta diária/semanal/quinzenal** de um vendedor = meta mensal ÷ dias úteis do mês, considerando só os dias da semana que ele trabalha.
- **Rollup automático**: venda do vendedor → soma no total da unidade → soma no total da empresa → soma no total da rede. Nenhum lançamento duplicado.
- **% atingido e valor faltante**: calculado em toda meta (vendedor, empresa, rede) = (total ÷ meta) × 100, e (meta − total).
- **Cores**: verde quando a meta é batida, vermelho quando não é — aplicado ao dia, à semana e ao mês.
- **Alerta automático**: dispara quando um vendedor fica **3 dias úteis seguidos** sem bater a meta diária, ou quando a soma de pontos dos **últimos 7 dias** é muito negativa (sugestão: ≤ −5).
- **Funcionário do mês**: escolhido automaticamente — sempre quem tem mais pontos no mês, por empresa/unidade e também na rede toda.
- **Horas por empresa**: somadas automaticamente a partir do horário de início/fim de cada atividade de consultoria lançada — não é um campo manual.
- **Horas por colaborador da consultoria**: somadas a partir do campo "responsável" de cada atividade, cruzando todas as empresas/unidades.
- **Dias de contrato**: dias corridos = hoje − início do contrato; dias restantes = fim do contrato − hoje.
- **DRE simplificada**: Receita (pagamentos de clientes marcados como pagos + contas a receber recebidas + lançamentos de entrada) − Despesa (contas a pagar pagas + lançamentos de saída) = Resultado líquido.

---

## 5. Módulos funcionais

1. **Agenda** — mensal, por empresa e por pessoa; menção automática de nome de colaborador/cliente marca o evento na agenda dele.
2. **Clientes** — perfil completo por empresa: agenda, faturamento, atividades, vendas & metas, pontuação, contrato, unidades.
3. **Unidades** — réplica dos mesmos módulos do cliente, dentro de cada filial, com gerente próprio.
4. **Vendas & Metas** — cadastro de vendedores, calendário diário de vendas colorido, metas calculadas automaticamente.
5. **Pontuação** — só superiores lançam; ranking, pódio e funcionário do mês automáticos; calendário de pontos.
6. **Painel da Rede** — visão consolidada de todos os clientes, ranking geral, meta da rede.
7. **Alertas** — lista de quem está em risco (meta ou pontuação).
8. **Financeiro** (só diretor) — dashboard, contas a pagar/receber, status de pagamento dos clientes, perfis & horas por empresa, horas da equipe, faturamento & meta futura.
9. **Contratos** — visão geral de todos os contratos, ordenados por vencimento.
10. **Possíveis Clientes** — lista ilimitada de leads/visitas futuras.
11. **Caixa de Feedback** — mensagens anônimas ou identificadas, sempre marcando empresa/unidade.
12. **Relatórios** — geração em PDF (impressão) e Word, por vendedor, por empresa e da rede geral.
13. **Gerenciar Acessos** — cadastro e troca de senha de colaboradores (ilimitado) e clientes.
14. **Perfil pessoal** — foto, frase de status e senha, para qualquer papel.

---

## 6. Requisitos técnicos para a reconstrução real

- **Backend + banco de dados**: Postgres (ou similar) para persistir tudo isso de forma real e segura — o protótipo usa um armazenamento simples de chave-valor que não é seguro nem serve para produção.
- **Autenticação**: senhas com hash, sessões ou JWT, controle de permissão por papel no backend (não só escondendo botões no front, como no protótipo).
- **Hospedagem própria**: domínio próprio, sem qualquer marca do Claude.
- **Geração de PDF/Word real**: no protótipo isso usa a função de impressão do navegador e um truque de HTML para Word; numa aplicação real, vale gerar PDF/DOCX no servidor.
- **Papel de "gerente"**: hoje modelado como um login vinculado à unidade; ao reconstruir, considerar uma tabela própria de usuários com papel (`role`) e vínculo (`empresa_id`, `unidade_id`) em vez de campos soltos.

---

## 6.1. Requisitos de proteção de dados (LGPD)

O sistema lida com dados pessoais de clientes (empresas, contatos, faturamento, contratos) e de colaboradores/vendedores (nome, desempenho, pontuação). Isso exige, na reconstrução como aplicação real:

**Segurança técnica**
- Senhas com hash (bcrypt/argon2) — nunca armazenadas nem transmitidas em texto puro.
- HTTPS obrigatório em toda a aplicação (criptografia em trânsito).
- Controle de permissão por papel aplicado **no servidor**, não só escondido na interface — hoje, no protótipo, qualquer pessoa com acesso ao código do navegador consegue contornar as telas e ler/editar tudo.
- Dados sensíveis (senha, dados financeiros) protegidos também em repouso no banco.
- Backups regulares e um plano simples de resposta a incidente (o que fazer em caso de vazamento).

**Governança e direitos do titular**
- Log de acesso e alteração de dados pessoais (quem acessou/alterou o quê e quando) — rastreabilidade é uma exigência central da LGPD.
- Mecanismo para atender pedidos de acesso, correção ou exclusão dos próprios dados (ex: um vendedor ou cliente que quer apagar seus dados ao encerrar o vínculo).
- Política de retenção definida — por quanto tempo os dados de um cliente/colaborador ficam guardados após o fim do vínculo, e processo de exclusão ao expirar esse prazo.
- Minimização de dados: coletar apenas o que é necessário para a finalidade (reavaliar campos como CPF, se não forem realmente indispensáveis).
- Base legal e, quando aplicável, consentimento registrado para o uso dos dados coletados (especialmente para os vendedores/colaboradores dos clientes, que não têm relação direta de emprego com a consultoria).

**Recomendação prática**: antes de publicar com dados reais, ter uma revisão jurídica (advogado ou DPO) confirmando a base legal de tratamento de cada tipo de dado do sistema, e formalizar isso em um Aviso de Privacidade acessível aos usuários dentro da própria aplicação.

---

## 7. Referência funcional

O arquivo `agenda-multiempresa.jsx` (React) implementa tudo isso de forma navegável e testável — use-o como referência de comportamento esperado, fluxos de tela e regras de cálculo, não como base de código para produção (não tem backend real).
