# ERP para Gestão de Pontos e Milhas

Sistema de gestão para empresa que compra, transfere e revende pontos de
programas de fidelidade. Controla estoque de milhas por custo médio ponderado,
integra os principais programas do mercado, e fecha o ciclo financeiro completo —
contas a pagar e receber, conciliação bancária, DRE e fluxo de caixa.

- **Setor:** Serviços financeiros / Mercado de milhas
- **Escala:** ~32.400 linhas de TypeScript, 52 tabelas, 257 migrations, 45 telas

---

## O problema

Empresa que negocia pontos e milhas opera um estoque com uma característica
incômoda: **o produto é fungível, mas cada unidade tem um custo diferente.**

Mil pontos comprados a R$ 40 e mil pontos comprados a R$ 55 viram dois mil
pontos indistinguíveis na conta do programa. Quando a empresa vende mil, quais ela
vendeu? A resposta determina se a operação deu lucro ou prejuízo — e ninguém
consegue responder olhando o extrato.

Isso cria problemas em cascata:

**Margem invisível.** Sem custo unitário confiável, a empresa vende achando que
ganhou e descobre no fim do mês que perdeu.

**Múltiplos programas, regras diferentes.** Cada companhia aérea e cada programa
bancário tem sua mecânica de transferência, bônus e clube. Controlar tudo em
planilha é onde a maioria das empresas do setor está — e é onde erro de fórmula
vira prejuízo real.

**Entrada de dados fragmentada.** Compra vem em e-mail, extrato vem em PDF ou
OFX, emissão vem em planilha. Digitar tudo à mão consome o dia e introduz erro.

**Financeiro desconectado do estoque.** A compra de pontos é uma despesa; a venda
é uma receita; a transferência entre contas é movimentação sem resultado. Se o
financeiro não conversa com o estoque, o DRE não reflete a operação.

---

## A solução

Um ERP construído em torno do controle de estoque por **custo médio ponderado**,
com o financeiro derivando das mesmas movimentações.

### Estoque de pontos

Toda entrada e saída passa por uma função central que recalcula o custo médio:

```
ENTRADA (compra ou crédito)
  valor_total = valor_total_anterior + valor_entrada
  saldo       = saldo_anterior + quantidade
  custo_medio = (valor_total / saldo) × 1000

SAÍDA (venda ou transferência)
  valor_saida = quantidade × (custo_medio / 1000)
  valor_total = valor_total_anterior - valor_saida
  saldo       = saldo_anterior - quantidade
  custo_medio = mantém
```

O custo médio é expresso por mil pontos, que é a unidade que o mercado usa. Saída
não altera o custo médio — só entrada altera, o que é a definição correta de média
ponderada e evita a distorção de recalcular na venda.

### Programas integrados

Telas dedicadas para os principais programas de fidelidade e clubes do mercado
brasileiro — companhias aéreas, programas bancários e de hotelaria — cada um com a
sua mecânica de transferência, bônus e status. Há também um módulo genérico, para
programas que não justificam tela própria.

### Operação comercial

- **Compras** de pontos, com e sem bonificação
- **Vendas** em três modalidades: direta, por localizador e em lote
- **Transferências** entre pessoas e entre programas
- **Conta família** e programas com clube
- **Parceiros, clientes, lojas e produtos**

### Entrada de dados automatizada

- **Importação de extrato OFX** dos bancos
- **OCR de PDF** para extrair dados de comprovantes
- **Upload de planilha** de emissões e de vendas

### Financeiro

- Contas a pagar e a receber
- Contas bancárias e cartões de crédito
- Conciliação bancária
- Lançamentos, centro de custos e classificação contábil
- Orçamento
- **DRE** e **fluxo de caixa**
- Dashboard financeiro

### Controle

- Perfis de acesso e usuários
- Log de atividades
- Upload de documentos

---

## Arquitetura

```
   ┌──────────────────────────────────────────────────────┐
   │                  APLICAÇÃO (React + Vite)            │
   │                                                      │
   │  ENTRADA DE DADOS                                    │
   │   ├── OFX  → importação de extrato bancário          │
   │   ├── OCR  → leitura de PDF (tesseract.js)           │
   │   └── XLSX → planilha de emissões e vendas           │
   │                                                      │
   │  OPERAÇÃO                                            │
   │   ├── Compras (direta e bonificada)                  │
   │   ├── Vendas (direta, localizador, lote)             │
   │   ├── Transferências (pessoas e pontos)              │
   │   └── Programas de fidelidade e clubes               │
   │                                                      │
   │  FINANCEIRO                                          │
   │   ├── Contas a pagar / receber                       │
   │   ├── Conciliação bancária                           │
   │   ├── Lançamentos e centro de custos                 │
   │   └── DRE · Fluxo de caixa · Orçamento               │
   └──────────────────────┬───────────────────────────────┘
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │              SUPABASE (PostgreSQL)                   │
   │                                                      │
   │   52 tabelas · 257 migrations versionadas            │
   │                                                      │
   │   ┌────────────────────────────────────────────┐     │
   │   │  atualizar_estoque_pontos()                │     │
   │   │  função central de custo médio ponderado   │     │
   │   │                                            │     │
   │   │  acionada por trigger em:                  │     │
   │   │   • compras (status concluído)             │     │
   │   │   • vendas                                 │     │
   │   │   • transferências                         │     │
   │   │   • bonificações                           │     │
   │   └────────────────────────────────────────────┘     │
   │                                                      │
   │   Row Level Security · Perfis de acesso              │
   └──────────────────────────────────────────────────────┘
```

---

## Stack

**Frontend:** React · TypeScript · Vite · Tailwind CSS · React Router
**Gráficos:** Chart.js · react-chartjs-2
**Processamento:** tesseract.js (OCR) · pdfjs-dist · SheetJS (xlsx)
**Backend:** Supabase (PostgreSQL, RLS)
**Deploy:** Vercel

---

## Decisões técnicas

### Custo médio no banco, não na aplicação

O recálculo acontece numa função Postgres acionada por trigger, não no código da
aplicação.

A razão é integridade: o estoque é alterado por compra, venda, transferência e
bonificação — quatro caminhos diferentes. Com a lógica na aplicação, cada caminho
precisaria lembrar de chamá-la, e um esquecimento produz estoque com valor errado
que ninguém percebe até o fechamento.

No banco, por trigger, é impossível movimentar estoque sem passar pelo cálculo.
Em sistema onde o número final é dinheiro, essa garantia vale mais que a
conveniência de depurar em JavaScript.

### Custo médio ponderado, não PEPS

O mercado de milhas trabalha com produto fungível: pontos de compras diferentes se
misturam na mesma conta e não são distinguíveis. PEPS exigiria rastrear lotes que
fisicamente não existem separados.

Média ponderada reflete a natureza do estoque e é o que o contador espera ver.

### Saída não altera o custo médio

Decisão que parece detalhe e é a diferença entre certo e errado. Só entrada
recalcula; venda consome ao custo vigente e mantém a média.

Recalcular na saída produziria custo médio que oscila conforme o volume vendido,
sem relação com o que foi pago — e o DRE deixaria de bater.

### Custo expresso por mil pontos

A unidade do sistema é R$ por mil pontos, que é como o mercado negocia. Trabalhar
em R$ por ponto geraria números com muitas casas decimais e erro de arredondamento
acumulado em operações de milhões de pontos.

### Tela própria por programa

Cada programa relevante tem sua tela, em vez de um cadastro genérico
parametrizado.

A parametrização seria mais elegante e não cabe: cada programa tem regra própria
de transferência, bônus, prazo e clube, e essas regras mudam com frequência. Tela
separada permite ajustar um programa sem risco de quebrar os outros. Para os casos
simples, existe o módulo genérico.

### Três formas de entrada de dados

OFX para extrato bancário, OCR para comprovante em PDF, planilha para emissões em
volume.

Cada formato corresponde a como o dado efetivamente chega na empresa. Exigir
digitação manual seria transferir para o operador um trabalho que a máquina faz —
e é onde entra a maior parte dos erros de lançamento.

### 257 migrations versionadas

Todo o histórico do schema está versionado. Em sistema que calcula valor de
estoque e gera DRE, saber exatamente o que mudou entre duas versões é requisito
para auditoria contábil, não conveniência de desenvolvimento.

---

## Estrutura

```
miles-points-erp/
├── src/
│   ├── pages/              # 45 telas
│   │   ├── (programas de fidelidade)
│   │   ├── (operação: compras, vendas, transferências)
│   │   ├── (financeiro: DRE, fluxo, conciliação)
│   │   └── (cadastros e controle)
│   ├── components/
│   │   ├── ImportarExtratoOFX.tsx
│   │   ├── PDFUploadOCR.tsx
│   │   ├── UploadPlanilhaEmissoes.tsx
│   │   └── (busca, tabelas, modais)
│   ├── contexts/           # autenticação
│   └── lib/                # Supabase, formatadores
├── supabase/
│   ├── migrations/         # 257 arquivos
│   └── scripts/
├── schema_final.sql
└── LOGICA_CUSTO_MEDIO.md   # documentação da regra de estoque
```

---

## Rodando

```bash
cp .env.example .env     # preencher URL e anon key do Supabase
npm install
npm run dev
```

**Banco:** aplicar `schema_final.sql` no SQL Editor do Supabase, ou rodar as
migrations em ordem.

---

## Roadmap

**Testes automatizados da função de custo médio.** É o coração do sistema e o
lugar onde um erro custa dinheiro. Uma suíte cobrindo entrada, saída,
transferência e bonificação deveria existir antes de qualquer outra coisa.

**Consolidação das migrations.** 257 arquivos refletem a evolução real do projeto,
mas dificultam a leitura por quem chega. Um schema consolidado como ponto de
partida, com as migrations mantidas como histórico, facilitaria o onboarding.

---

> Sanitizado para publicação. Nome da empresa, e-mails, hash de senha e
> identificadores foram substituídos por valores fictícios. Nenhum dado de
> cliente, parceiro ou movimentação financeira acompanha estes arquivos.
