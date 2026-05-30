# 📒 Caderno Temático: Educação Financeira para Iniciantes com NotebookLM

> **Desafio de Projeto — DIO | Explorando IA como Ferramenta de Aprendizagem Ativa**

---

## 🧭 Sumário

1. [Contexto e Objetivos](#-contexto-e-objetivos)
2. [Por que Educação Financeira?](#-por-que-educação-financeira)
3. [Curadoria de Fontes](#-curadoria-de-fontes)
4. [Engenharia de Prompts e Cicatrizes](#-engenharia-de-prompts-e-cicatrizes)
5. [Miniguia de Estudo](#-miniguia-de-estudo-entrega-final)
6. [Glossário de Conceitos](#-glossário-de-conceitos)
7. [Prompts Reutilizáveis para Revisão](#-prompts-reutilizáveis-para-revisão-futura)
8. [Reflexão Final](#-reflexão-final)

---

## 📌 Contexto e Objetivos

### O que é este projeto?

Este repositório documenta a construção de um **Caderno Temático no NotebookLM**, ferramenta de IA da Google que permite fazer perguntas inteligentes sobre documentos que você mesmo selecionou. O tema escolhido foi **Educação Financeira Introdutória** — um assunto de alta relevância prática e que impacta diretamente a qualidade de vida das pessoas.

### Por que usar o NotebookLM?

O NotebookLM funciona como um "tutor particular" que conhece apenas as fontes que você forneceu. Isso garante respostas fundamentadas, citando os trechos exatos dos documentos — o que é especialmente útil para quem está aprendendo e precisa verificar a veracidade do que a IA responde.

### Objetivos de Estudo

| # | Objetivo | Status |
|---|----------|--------|
| 1 | Compreender os fundamentos de finanças pessoais (receita, despesa, saldo) | ✅ Concluído |
| 2 | Entender o conceito e a importância de uma reserva de emergência | ✅ Concluído |
| 3 | Conhecer os principais tipos de investimentos para iniciantes | ✅ Concluído |
| 4 | Aprender a elaborar um orçamento pessoal funcional | ✅ Concluído |
| 5 | Entender o impacto das dívidas e como sair delas | ✅ Concluído |

---

## 💡 Por que Educação Financeira?

De acordo com dados da ANBIMA e do Banco Central do Brasil, mais de **70% dos brasileiros não fazem controle financeiro regular** e grande parte da população adulta nunca foi formalmente ensinada sobre dinheiro. A educação financeira é uma habilidade essencial que, apesar de sua importância, raramente é ensinada nas escolas.

Estudar esse tema com o auxílio de IA permite:

- Aprender no seu próprio ritmo, com fontes confiáveis
- Fazer perguntas sem julgamento
- Organizar o conhecimento de forma personalizada
- Usar a IA como uma ferramenta ativa — não passiva — de aprendizagem

---

## 📚 Curadoria de Fontes

As fontes abaixo foram selecionadas por serem **abertas, confiáveis, produzidas por instituições oficiais** e adequadas para iniciantes. Todas foram inseridas no NotebookLM em formato PDF ou texto.

---

### 📄 Fonte 1 — Caderno de Educação Financeira: Gestão de Finanças Pessoais (Banco Central do Brasil)

- **Instituição:** Banco Central do Brasil (BCB)
- **Tipo:** PDF oficial
- **Link:** [https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cef_01/caderno_cidadania_financeira.pdf](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cef_01/caderno_cidadania_financeira.pdf)
- **Por que escolhi:** É uma publicação oficial, linguagem acessível, cobre orçamento, gastos, dívidas e planejamento. Ideal como base conceitual.

---

### 📄 Fonte 2 — Guia de Educação Financeira para Jovens (CVM — Comissão de Valores Mobiliários)

- **Instituição:** CVM
- **Tipo:** PDF educacional
- **Link:** [https://www.gov.br/cvm/pt-br/assuntos/educacional/publicacoes-cvm/jovens.pdf](https://www.gov.br/cvm/pt-br/assuntos/educacional/publicacoes-cvm/jovens.pdf)
- **Por que escolhi:** Aborda de forma prática o comportamento financeiro, consumo consciente e primeiros investimentos, com foco em jovens adultos.

---

### 📄 Fonte 3 — Meu Bolso em Dia (Febraban)

- **Instituição:** Febraban (Federação Brasileira de Bancos)
- **Tipo:** Material educacional em PDF
- **Link:** [https://www.febraban.org.br/educacaofinanceira](https://www.febraban.org.br/educacaofinanceira)
- **Por que escolhi:** Foco em planejamento do orçamento doméstico, com linguagem simples e exemplos práticos voltados ao cotidiano brasileiro.

---

### 📄 Fonte 4 — Como se Planejar Financeiramente (ENEF / Vida e Dinheiro)

- **Instituição:** Estratégia Nacional de Educação Financeira (ENEF) — Governo Federal
- **Tipo:** Cartilha em PDF
- **Link:** [https://www.vidaedinheiro.gov.br/](https://www.vidaedinheiro.gov.br/)
- **Por que escolhi:** Traz conceitos de reserva de emergência, metas financeiras e controle do orçamento com exemplos do dia a dia.

---

### 📄 Fonte 5 — Tesouro Direto: Guia do Investidor Iniciante (Tesouro Nacional)

- **Instituição:** Tesouro Nacional
- **Tipo:** PDF informativo oficial
- **Link:** [https://www.tesourodireto.com.br/data/files/32/C7/13/63/B2CB7610A3E4A6B6780C4EA8/Guia_do_Investidor_Iniciante.pdf](https://www.tesourodireto.com.br/data/files/32/C7/13/63/B2CB7610A3E4A6B6780C4EA8/Guia_do_Investidor_Iniciante.pdf)
- **Por que escolhi:** Apresenta o funcionamento do Tesouro Direto de forma simples, ideal para entender como começar a investir com segurança.

---

## 🧪 Engenharia de Prompts e Cicatrizes

Esta seção documenta as perguntas feitas ao NotebookLM, as variações testadas, as respostas obtidas e os aprendizados do processo (inclusive os erros — as "cicatrizes").

---

### 🔹 Bloco 1 — Orçamento Pessoal

#### Prompt inicial (versão 1)
> _"O que é orçamento pessoal?"_

**Problema encontrado:** A resposta foi vaga e genérica demais. O NotebookLM trouxe uma definição básica sem citar nenhuma das fontes com profundidade.

#### Prompt refinado (versão 2)
> _"Com base nos documentos do Banco Central e da ENEF, como um iniciante deve montar seu primeiro orçamento pessoal? Quais são os passos práticos sugeridos?"_

**Resposta obtida (resumo):** O NotebookLM citou o Caderno do BCB explicando a metodologia de listar todas as receitas e despesas mensais, separando despesas fixas (aluguel, contas) das variáveis (alimentação, lazer). A ENEF complementou com a sugestão de usar a "regra dos três envelopes": necessidades, desejos e investimentos/poupança.

**Aprendizado:** Prompts com perguntas abertas geram respostas rasas. Especificar as fontes e pedir "passos práticos" melhora muito a qualidade da resposta.

---

### 🔹 Bloco 2 — Reserva de Emergência

#### Prompt inicial (versão 1)
> _"O que é reserva de emergência?"_

**Problema encontrado:** Resposta correta, mas sem contextualizar o valor ideal nem onde guardar.

#### Prompt refinado (versão 2)
> _"Segundo os materiais disponíveis, qual deve ser o valor ideal de uma reserva de emergência e onde é mais recomendado guardar esse dinheiro para um iniciante? Por quê?"_

**Resposta obtida (resumo):** O BCB e a ENEF indicam que a reserva ideal é de **3 a 6 meses de despesas mensais**, podendo chegar a 12 meses para autônomos. Os documentos recomendam guardar em aplicações de **liquidez diária** como poupança ou CDB com liquidez diária — não em investimentos de longo prazo, pois o objetivo é acessibilidade imediata.

**Aprendizado:** Incluir "por quê" no final do prompt força a IA a justificar as respostas, tornando o aprendizado mais completo.

---

### 🔹 Bloco 3 — Dívidas e Juros

#### Prompt inicial (versão 1)
> _"Como sair das dívidas?"_

**Problema encontrado:** Resposta genérica com dicas comuns. Sem referência específica às fontes.

#### Prompt refinado (versão 2)
> _"Com base nos documentos carregados, quais estratégias são sugeridas para quem tem múltiplas dívidas e não sabe por onde começar? Existe alguma metodologia específica mencionada nos textos?"_

**Resposta obtida (resumo):** O material da Febraban e do BCB menciona duas abordagens: o **método da bola de neve** (quitar primeiro as menores dívidas para ganhar motivação) e o **método da avalanche** (quitar primeiro as dívidas com maiores juros para economizar mais no total). O BCB alerta especialmente para o perigo do **rotativo do cartão de crédito**, que pode ter juros acima de 400% ao ano.

**Cicatriz registrada:** Na primeira tentativa com o prompt vago, a IA citou uma fonte que não estava carregada no notebook. Lição: sempre verificar as referências que o NotebookLM aponta. A ferramenta pode alucinar se a pergunta for muito genérica.

---

### 🔹 Bloco 4 — Primeiros Investimentos

#### Prompt inicial (versão 1)
> _"Quais são os melhores investimentos para iniciantes?"_

**Problema encontrado:** A resposta listou investimentos que não estavam nas fontes carregadas (como ações e FIIs), o que indicou que a IA "saiu" das fontes para responder.

#### Prompt refinado (versão 2)
> _"Com base EXCLUSIVAMENTE nos documentos que você tem acesso, quais investimentos são recomendados para quem está começando do zero, sem experiência prévia?"_

**Resposta obtida (resumo):** O Guia do Tesouro Direto e o material da CVM indicam três opções principais para iniciantes: **Poupança** (liquidez, mas baixo rendimento), **CDB** (Certificado de Depósito Bancário, seguro pelo FGC até R$250 mil) e **Tesouro Selic** (acompanha a taxa básica de juros, alta liquidez, baixo risco). O material da CVM enfatiza que o primeiro passo antes de investir é **quitar dívidas de alto custo**.

**Aprendizado:** A instrução "com base EXCLUSIVAMENTE nos documentos" é essencial para evitar que o NotebookLM misture conhecimento geral com o conteúdo das fontes.

---

### 🔹 Bloco 5 — Comportamento Financeiro

#### Prompt (versão única, bem elaborada)
> _"Os documentos mencionam algum comportamento ou viés psicológico que leva as pessoas a tomarem decisões financeiras ruins? Como combatê-los?"_

**Resposta obtida (resumo):** O Guia da CVM aborda o conceito de **consumo impulsivo** e o impacto das emoções nas decisões financeiras. Cita que compras por impulso frequentemente ocorrem em momentos de estresse ou para "recompensar" momentos difíceis. A recomendação é adotar a **regra das 24h**: antes de qualquer compra não planejada acima de um determinado valor, esperar 24 horas para decidir.

**Aprendizado:** Perguntas sobre comportamento e psicologia geram respostas ricas quando os documentos as contemplam. Vale a pena incluir fontes que abordem o lado comportamental das finanças.

---

## 📖 Miniguia de Estudo — Entrega Final

### 1. Resumo: Fundamentos de Finanças Pessoais

Finanças pessoais se baseiam em um princípio simples: **gastar menos do que se ganha**. Para isso, é fundamental:

- **Conhecer sua receita:** Todo dinheiro que entra (salário, freelances, etc.)
- **Mapear suas despesas:** Tudo que sai — fixas (aluguel, plano de saúde) e variáveis (alimentação, lazer)
- **Calcular o saldo:** Receita − Despesas = o que sobra (ou o que falta)

Se o saldo é negativo, há um problema de fluxo de caixa. Se é positivo, há uma oportunidade de guardar e investir.

---

### 2. Resumo: O Orçamento Pessoal

Um orçamento funciona como um "mapa do mês". Os passos práticos são:

1. **Liste todas as fontes de renda do mês**
2. **Liste todas as despesas (inclusive as anuais divididas por 12)**
3. **Categorize:** Moradia, Alimentação, Transporte, Saúde, Lazer, Educação
4. **Defina limites por categoria**
5. **Registre os gastos diariamente** (planilha, app ou caderno)
6. **Revise mensalmente** e ajuste o que for necessário

> 💡 **Dica prática:** A regra 50-30-20 é um bom ponto de partida — 50% para necessidades, 30% para desejos e 20% para poupança/investimentos.

---

### 3. Resumo: Reserva de Emergência

A reserva de emergência é uma quantia guardada para imprevistos (demissão, doença, conserto urgente). Sem ela, qualquer emergência vira dívida.

- **Valor ideal:** 3 a 6 meses de despesas mensais (até 12 meses para autônomos)
- **Onde guardar:** Conta com liquidez diária — Poupança, CDB diário ou Tesouro Selic
- **Regra:** Não investir a reserva em nada de longo prazo ou de risco
- **Prioridade:** Montar a reserva antes de começar a investir

---

### 4. Resumo: Dívidas — Como Sair e Como Evitar

**Para sair:**
- Liste todas as dívidas (valor total, taxa de juros, parcelas)
- Priorize quitar as de juros mais altos primeiro (evita o efeito bola de neve)
- Se necessário, negocie com o credor (muitos oferecem descontos para pagamento à vista)
- Evite o parcelamento excessivo — ele esconde o custo real das compras

**Para evitar:**
- Nunca use o rotativo do cartão de crédito (juros acima de 400% ao ano)
- Evite compras impulsivas (use a regra das 24h)
- Não assuma dívidas para pagar outras dívidas

---

### 5. Resumo: Primeiros Investimentos

Antes de investir, certifique-se de que:
- ✅ Suas dívidas de alto custo estão quitadas
- ✅ Sua reserva de emergência está formada
- ✅ Você entende minimamente o produto em que vai aplicar

**Investimentos recomendados para iniciantes:**

| Investimento | Risco | Liquidez | Indicado para |
|---|---|---|---|
| Poupança | Baixo | Alta (diária) | Reserva de emergência |
| CDB com liquidez diária | Baixo | Alta | Reserva + primeiros passos |
| Tesouro Selic | Baixo | Alta (D+1) | Reserva + objetivo de curto prazo |
| Tesouro IPCA+ | Baixo-Médio | Média | Proteção contra inflação (longo prazo) |

> ⚠️ **Atenção:** Rentabilidade passada não garante rentabilidade futura. Sempre verifique o prazo e as condições do investimento antes de aplicar.

---

## 📝 Glossário de Conceitos

| Termo | Definição |
|---|---|
| **Receita** | Todo valor que entra no seu orçamento (salário, aluguéis, freelances, etc.) |
| **Despesa fixa** | Gasto que ocorre todo mês com valor previsível (aluguel, plano de saúde) |
| **Despesa variável** | Gasto que muda de valor a cada mês (alimentação, lazer, combustível) |
| **Orçamento pessoal** | Planejamento de quanto entra e quanto sai de dinheiro em determinado período |
| **Reserva de emergência** | Quantia guardada para imprevistos, correspondente a 3-12 meses de despesas |
| **Liquidez** | Facilidade e velocidade com que um investimento pode ser convertido em dinheiro disponível |
| **Juros compostos** | Juros calculados sobre o valor principal mais os juros já acumulados (juros sobre juros) |
| **FGC** | Fundo Garantidor de Créditos — garante depósitos em bancos até R$ 250 mil por CPF por instituição |
| **CDB** | Certificado de Depósito Bancário — título emitido por bancos, protegido pelo FGC |
| **Tesouro Direto** | Programa do governo federal que permite investir em títulos públicos com baixo valor inicial |
| **Tesouro Selic** | Título do Tesouro Direto que acompanha a taxa básica de juros (Selic) — ideal para iniciantes |
| **IPCA** | Índice de Preços ao Consumidor Amplo — principal indicador oficial de inflação no Brasil |
| **Renda fixa** | Categoria de investimentos em que as regras de rendimento são definidas no momento da aplicação |
| **Renda variável** | Categoria de investimentos cujo retorno não é previsível (ações, FIIs, criptomoedas) |
| **Rotativo do cartão** | Modalidade de crédito ativada quando a fatura do cartão não é paga integralmente — tem os juros mais altos do mercado |
| **Juros abusivos** | Taxa de juros muito acima da média de mercado, comum em empréstimos pessoais e cartão de crédito |
| **Método avalanche** | Estratégia de quitar dívidas priorizando as de maior taxa de juros |
| **Método bola de neve** | Estratégia de quitar dívidas priorizando as de menor valor total (motivação psicológica) |
| **Regra 50-30-20** | Divisão do orçamento: 50% necessidades, 30% desejos, 20% poupança/investimentos |
| **Consumo consciente** | Prática de avaliar necessidade, impacto e custo-benefício antes de realizar uma compra |

---

## 🔄 Prompts Reutilizáveis para Revisão Futura

Use estes prompts diretamente no NotebookLM (com as mesmas fontes carregadas) para revisar e aprofundar os temas estudados:

### 🔁 Revisão Rápida
```
Com base nos documentos, faça um resumo em 5 tópicos dos conceitos mais importantes sobre [tema] para alguém que nunca estudou o assunto.
```

### 🔁 Perguntas de Fixação
```
Elabore 5 perguntas de múltipla escolha sobre [tema] com gabarito, baseadas exclusivamente nos documentos carregados.
```

### 🔁 Aplicação Prática
```
Crie um exemplo prático e realista de como uma pessoa com renda de R$ 2.500/mês poderia aplicar os conceitos de [tema] na vida real, conforme os documentos indicam.
```

### 🔁 Comparação de Conceitos
```
Com base nos documentos, qual a diferença entre [conceito A] e [conceito B]? Em que situação cada um é mais adequado?
```

### 🔁 Checklist de Ação
```
A partir dos materiais disponíveis, crie um checklist com os primeiros 10 passos que uma pessoa deve seguir para começar a organizar sua vida financeira do zero.
```

### 🔁 Identificação de Lacunas
```
Com base no que aprendi até agora sobre [tema], o que os documentos não cobrem ou abordam de forma superficial? Que outros assuntos eu deveria estudar a seguir?
```

### 🔁 Glossário Dinâmico
```
Identifique os 10 termos técnicos mais importantes mencionados nos documentos sobre [tema] e explique cada um com uma frase simples e um exemplo do cotidiano.
```

---

## 💭 Reflexão Final

Este projeto mostrou que **a IA é tão útil quanto as perguntas que fazemos a ela**. Prompts vagos geram respostas rasas. Prompts bem estruturados — com contexto, escopo e intenção clara — geram respostas muito mais ricas e confiáveis.

O NotebookLM se destacou por **citar as fontes** em cada resposta, o que permitiu verificar e validar o que estava sendo aprendido. Isso é especialmente valioso em temas como finanças, onde informações incorretas podem causar prejuízo real.

**Principal aprendizado do processo:**
> Usar IA para estudar não é sobre "pedir respostas prontas". É sobre fazer as perguntas certas, questionar as respostas, verificar as fontes e construir seu próprio entendimento — com a IA como parceira, não como substituta do pensamento crítico.

---

## 🛠️ Ferramentas Utilizadas

- [NotebookLM](https://notebooklm.google.com/) — Google
- [GitHub](https://github.com/) — repositório e portfólio
- Fontes abertas em PDF de instituições brasileiras oficiais

---

## 👩‍💻 Autora

**Izabela Quirino**
Assistente Executiva em transição de carreira para Tecnologia | Estudante de Python

[![LinkedIn](https://img.shields.io/badge/LinkedIn-izabela--quirino-blue?style=flat&logo=linkedin)](https://linkedin.com/in/izabela-quirino)

---

> _Projeto desenvolvido como parte do desafio prático da [DIO — Digital Innovation One](https://www.dio.me/), com foco em uso ativo de Inteligência Artificial como ferramenta de aprendizagem._
