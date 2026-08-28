# Guia-e-Estudos-Introducao-ao-Mercado-Financeiro
Projeto desenvolvido durante o curso da DIO para explorar fundamentos do mercado financeiro utilizando o NotebookLM como ferramenta de apoio aos estudos, curadoria de fontes e engenharia de prompts.

📊 Introdução ao Mercado Financeiro com NotebookLM
📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO, com o objetivo de explorar o uso de Inteligência Artificial como ferramenta de apoio à aprendizagem.

O tema escolhido para o caderno temático foi Introdução ao Mercado Financeiro. Para o desenvolvimento do estudo, utilizei o NotebookLM, reunindo diferentes fontes e elaborando prompts para compreender conceitos fundamentais relacionados ao funcionamento do mercado financeiro.

O projeto também busca documentar não apenas os resultados obtidos, mas o processo de interação com a IA, incluindo diferentes estratégias de prompts, dificuldades encontradas e ajustes realizados durante o estudo.

🎯 Objetivos de estudo

Os principais objetivos deste caderno foram:

- entender o que é o mercado financeiro e qual sua função;
- compreender o funcionamento básico do Sistema Financeiro Nacional (SFN);
- conhecer os principais participantes e instituições do mercado;
- diferenciar os mercados monetário, de crédito, de capitais e cambial;
- compreender conceitos fundamentais como risco, retorno e liquidez;
- conhecer as características básicas da renda fixa e da renda variável;
- entender o funcionamento básico de ações e outros ativos financeiros;
- construir uma base conceitual para estudos futuros sobre finanças e investimentos.

# 📚 Curadoria de fontes

Para construir o caderno, foram adicionadas diversas fontes ao NotebookLM, principalmente videoaulas e um livro utilizado como referência teórica.

## Fontes principais

### 1. Mercado Financeiro — Beatriz Selan

**Tipo:** Livro / PDF  
**Autora:** Beatriz Selan  
**Editora:** SESES

O livro foi utilizado como uma das principais referências teóricas para o estudo.

Entre os assuntos abordados estão:

- Sistema Financeiro Nacional;
- mercados financeiros;
- risco;
- renda fixa;
- mercado de ações;
- risco e retorno;
- carteiras de investimento;
- derivativos.

---

### 2. Canal por Finanças 101 - Curso de Mercado Financeiro e de Capitais

**Tipo:** Playlist

🔗 https://www.youtube.com/watch?v=VQEKO9nokUg&list=PLRYmNZ_ktVo9lTIrJvGgDFNQ0nzIY-6n9

**Contribuição para o estudo:**  
- A playlist contem 14 vídeo aulas que complementam o conteúdo do livro

# 🤖 Engenharia de Prompts

No início do projeto, minha interação com o NotebookLM foi bastante simples. 
Minha principal instrução era pedir para que a ferramenta atuasse como um professor
e explicasse os conteúdos presentes nas fontes.

A partir dessa primeira abordagem, percebi que poderia estruturar melhor as perguntas
para controlar o nível de profundidade, a organização das respostas e a forma como
os conceitos eram apresentados.

Assim, os prompts foram evoluindo de perguntas abertas para instruções mais
específicas, com definição de contexto, objetivo, formato da resposta e uso das fontes.

---

## Prompt 1 — Primeira abordagem

### Prompt

> Atue como um professor de mercado financeiro e me ensine os principais conceitos
> presentes nas fontes que forneci. Considere que sou iniciante no assunto.

### Objetivo

Obter uma visão geral do conteúdo e identificar os principais assuntos que deveriam
ser estudados.

### Limitação percebida

O prompt define o papel da IA e o nível de conhecimento do aluno, mas ainda é bastante
aberto. Como existem muitas fontes no NotebookLM, uma pergunta desse tipo pode gerar
uma resposta muito extensa e abordar vários assuntos ao mesmo tempo.

Essa primeira tentativa mostrou a necessidade de dividir o conteúdo em tópicos menores.

---

## Prompt 2 — Criando uma sequência de estudos

### Prompt

> Atue como um professor de mercado financeiro para um aluno iniciante.
>
> Utilizando somente as fontes fornecidas, explique o que é o Sistema Financeiro
> Nacional.
>
> Estruture a resposta da seguinte maneira:
>
> 1. definição simples;
> 2. qual é sua função;
> 3. quem participa desse sistema;
> 4. exemplo prático;
> 5. resumo em até cinco linhas.
>
> Evite utilizar termos técnicos sem explicá-los.

### Resultado

Em vez de pedir uma explicação sobre todo o mercado financeiro de uma só vez, o objetivo foi utilizar a IA para estruturar uma trilha de aprendizagem. Incluiu nível de conhecimento, não utilizar termos técnicos sem antes explicá-los, ordem da resposta, tornando mais específico o nível da consulta. O prompt deixa de solicitar vários assuntos simultaneamente e passa a trabalhar com um único conceito, SFN. Além disso, define explicitamente o formato esperado ajuda a evitar respostas muito abertas.

## Prompt 6 — Revisão

### Prompt

> Com base exclusivamente nas fontes disponíveis, crie uma revisão de introdução ao
> mercado financeiro.
>
> Organize a revisão em:
>
> 1. Sistema Financeiro Nacional;
> 2. agentes e instituições;
> 3. mercado monetário;
> 4. mercado de crédito;
> 5. mercado de capitais;
> 6. mercado cambial;
> 7. risco e retorno;
> 8. renda fixa;
> 9. renda variável e ações.
>
> Para cada tópico apresente:
>
> - conceito;
> - por que ele é importante;
> - exemplo;
> - erro comum de um iniciante.
>
> Finalize com 10 perguntas de revisão, sem apresentar as respostas.

### Resultado

Aqui a resposta consolida os diferentes tópicos estudados em um único material de revisão.

# 🩹 Cicatrizes e Troubleshooting

Um dos principais aprendizados durante a utilização do NotebookLM foi perceber que
pedir apenas para a IA "atuar como professor" não garante, por si só, uma boa
experiência de aprendizagem.

A principal mudança durante o projeto foi sair de:

> "Atue como professor e me explique X."

para uma estrutura mais completa:

> **Papel + contexto + conteúdo + restrições + formato da resposta + objetivo**

# 📖 Aqui está um mini guia de estudos obtido pelo último prompt

## 1. 🏦 Sistema Financeiro Nacional (SFN)

### Conceito

O **Sistema Financeiro Nacional (SFN)** é o conjunto de instituições financeiras, regras e ferramentas responsável por captar recursos das pessoas e empresas que possuem dinheiro disponível — os chamados **agentes superavitários ou poupadores** — e direcioná-los para aqueles que precisam de recursos para realizar investimentos ou consumo — os **agentes deficitários ou tomadores**.

Esse processo de transferência de recursos é conhecido como **intermediação financeira**.

### Por que é importante?

O SFN atua como um dos motores do crescimento e do desenvolvimento econômico do país.

Sem ele, seria muito mais difícil e inseguro para quem possui recursos disponíveis encontrar agentes confiáveis que precisam de dinheiro para financiar investimentos e atividades produtivas.

### Exemplo

Uma pessoa deposita parte de suas economias em uma instituição financeira. O banco pode utilizar os recursos captados para conceder empréstimos ou financiamentos a outras pessoas e empresas.

### ⚠️ Erro comum

Acreditar que a única função do SFN é guardar dinheiro em contas bancárias.

Sua função principal envolve a **intermediação financeira**, permitindo que a poupança disponível na economia seja direcionada de forma organizada para agentes que necessitam de recursos.

---

## 2. 🏛️ Agentes e Instituições

### Conceito

O Sistema Financeiro Nacional pode ser compreendido a partir de diferentes grupos de instituições.

O **Subsistema Normativo** é responsável pela elaboração de regras, regulamentação e supervisão do mercado. Entre os principais órgãos estão:

- **Conselho Monetário Nacional (CMN)**;
- **Banco Central do Brasil (Bacen)**;
- **Comissão de Valores Mobiliários (CVM)**.

Já o **Subsistema de Intermediação**, ou operativo, é composto pelas instituições que efetivamente realizam as operações financeiras.

Entre elas estão:

- bancos comerciais;
- bancos múltiplos;
- bancos de investimento;
- corretoras;
- distribuidoras de valores mobiliários.

### Por que é importante?

Essa estrutura permite regular e supervisionar o funcionamento do mercado financeiro, contribuindo para:

- proteção dos investidores;
- estabilidade do sistema financeiro;
- cumprimento das normas;
- redução de fraudes e abusos.

### Exemplo

A **CVM** atua na regulamentação e fiscalização do mercado de valores mobiliários, enquanto o **Banco Central** supervisiona diferentes instituições integrantes do sistema financeiro.

### ⚠️ Erro comum

Confundir as atribuições do **CMN** e do **Banco Central**.

De forma simplificada:

- o **CMN** estabelece diretrizes e normas;
- o **Banco Central** executa políticas e exerce atividades de supervisão e fiscalização dentro de suas competências.

---

## 3. 💵 Mercado Monetário

### Conceito

O **mercado monetário** está relacionado ao controle da liquidez da economia e às operações financeiras de curto e curtíssimo prazo.

Nesse mercado são realizadas operações entre instituições financeiras e autoridades monetárias, utilizando instrumentos como títulos públicos e operações compromissadas.

Taxas como **Selic** e **CDI** possuem grande importância nesse ambiente.

### Por que é importante?

O mercado monetário é um dos principais canais utilizados para a execução da **política monetária**.

Por meio de operações envolvendo títulos públicos, o Banco Central pode influenciar a quantidade de dinheiro disponível na economia e as taxas de juros.

### Exemplo

Bancos podem realizar operações compromissadas de curto prazo, utilizando títulos públicos para administrar suas necessidades de caixa.

### ⚠️ Erro comum

Confundir o **CDI** com um investimento que pode ser comprado diretamente por uma pessoa física.

O CDI está relacionado às operações realizadas entre instituições financeiras e também é amplamente utilizado como **referência de rentabilidade** para diversos investimentos.

---

## 4. 💳 Mercado de Crédito

### Conceito

O **mercado de crédito** busca suprir as necessidades de recursos de curto e médio prazos de pessoas e empresas.

As operações podem ocorrer por meio de:

- empréstimos;
- financiamentos;
- crédito pessoal;
- capital de giro;
- antecipação de recebíveis.

### Por que é importante?

O mercado de crédito permite antecipar recursos para consumo e investimento.

Para as empresas, também pode fornecer recursos necessários para manter suas operações e financiar o capital de giro.

### Exemplo

Uma empresa pode antecipar o recebimento de duplicatas por meio de uma instituição financeira para obter recursos imediatamente e cumprir suas obrigações de curto prazo.

### ⚠️ Erro comum

Observar apenas a taxa básica de juros ao avaliar um empréstimo.

O custo final do crédito também pode envolver fatores como:

- risco de inadimplência;
- custos administrativos;
- tributos;
- margem da instituição financeira.

A diferença entre o custo de captação do banco e a taxa cobrada de seus clientes está relacionada ao conceito de **spread bancário**.

---

## 5. 📈 Mercado de Capitais

### Conceito

O **mercado de capitais** permite direcionar recursos de investidores para empresas que precisam financiar investimentos de médio e longo prazo.

Entre seus principais instrumentos estão:

- ações;
- debêntures;
- outros valores mobiliários.

As ações representam participação no capital de uma empresa, enquanto as debêntures representam títulos de dívida emitidos por empresas.

### Por que é importante?

O mercado de capitais permite que empresas obtenham recursos diretamente dos investidores, ampliando suas possibilidades de financiamento.

Também oferece aos investidores alternativas para aplicar seus recursos.

### Exemplo

Uma empresa pode emitir **debêntures** para captar recursos destinados à construção de uma nova fábrica, ferrovia ou outro projeto de longo prazo.

### ⚠️ Erro comum

Não compreender a diferença entre **mercado primário** e **mercado secundário**.

No mercado primário ocorre a emissão de novos títulos ou ações e pode haver entrada de recursos para a empresa.

No mercado secundário, os investidores negociam entre si ativos que já foram emitidos anteriormente.

---

## 6. 💱 Mercado Cambial

### Conceito

O **mercado cambial** é o ambiente em que são realizadas operações envolvendo diferentes moedas.

A **taxa de câmbio** representa a relação de preço entre duas moedas, como o Real e o Dólar.

### Por que é importante?

O mercado cambial é fundamental para:

- importações;
- exportações;
- investimentos internacionais;
- remessas internacionais;
- pagamento de obrigações em moedas estrangeiras.

### Exemplo

Uma empresa brasileira que importa mercadorias dos Estados Unidos precisa realizar uma operação de câmbio para converter reais em dólares e realizar o pagamento ao fornecedor.

### ⚠️ Erro comum

Acreditar que mudanças na cotação do dólar afetam apenas pessoas que viajam ou empresas que negociam diretamente com outros países.

Variações cambiais também podem alterar o preço de produtos importados, matérias-primas e outros custos da economia.

---

## 7. ⚖️ Risco e Retorno

### Conceito

**Risco** e **retorno** são dois conceitos fundamentais nas decisões financeiras.

O **risco** representa a incerteza relacionada aos resultados de um investimento e à possibilidade de perdas.

O **retorno** representa o ganho ou perda obtido a partir de determinado investimento durante um período.

De forma geral, investimentos com maior risco tendem a exigir uma expectativa maior de retorno por parte dos investidores.

### Por que é importante?

A relação entre risco e retorno está presente na avaliação de praticamente qualquer investimento.

Ela permite comparar diferentes alternativas e construir estratégias de investimento compatíveis com os objetivos do investidor.

### Exemplo

Um investidor pode escolher entre:

- um título público, normalmente associado a menor risco de crédito;
- ações de uma empresa, cujo preço pode apresentar oscilações significativamente maiores.

### ⚠️ Erro comum

Buscar retornos muito elevados acreditando que eles podem ser obtidos sem assumir riscos adicionais.

Promessas de rentabilidade muito acima das alternativas existentes no mercado sem uma explicação clara sobre os riscos devem ser avaliadas com cuidado.

---

## 8. 💰 Renda Fixa

### Conceito

Os investimentos de **renda fixa** possuem regras de remuneração definidas no momento da aplicação.

Eles podem ser:

### Prefixados

A taxa de juros é conhecida no momento da contratação.

### Pós-fixados

A remuneração acompanha algum indicador, como:

- Selic;
- CDI.

### Híbridos

Podem combinar uma taxa fixa com a variação de algum índice, como a inflação.

### Por que é importante?

A renda fixa oferece diferentes possibilidades de planejamento financeiro e é utilizada tanto por investidores quanto por governos, bancos e empresas para captar recursos.

Exemplos incluem:

- títulos públicos;
- CDBs;
- debêntures;
- LCI;
- LCA.

### Exemplo

Um investidor compra um título público prefixado que oferece determinada taxa de retorno caso seja mantido até o vencimento.

### ⚠️ Erro comum

Acreditar que **renda fixa significa ausência de risco**.

Títulos de renda fixa podem apresentar:

- risco de crédito;
- risco de liquidez;
- risco de mercado.

Um título vendido antes do vencimento pode apresentar ganho ou perda devido à **marcação a mercado**.

---

## 9. 📊 Renda Variável e Ações

### Conceito

Na **renda variável**, os resultados futuros do investimento não são conhecidos previamente.

Os preços dos ativos podem variar de acordo com:

- desempenho das empresas;
- expectativas do mercado;
- cenário econômico;
- taxas de juros;
- oferta e demanda.

Uma **ação** representa uma parcela do capital social de uma empresa.

Ao adquirir uma ação, o investidor torna-se acionista da companhia.

### Por que é importante?

O mercado de ações permite que investidores participem dos resultados das empresas e que companhias obtenham recursos por meio do mercado de capitais.

O retorno pode ocorrer através de:

- valorização das ações;
- dividendos;
- outros proventos.

### Exemplo

Um investidor pode adquirir ações de determinada empresa negociadas na bolsa e participar dos resultados econômicos da companhia.

### ⚠️ Erro comum

Confundir o **preço de mercado** de uma ação com seu **valor econômico ou intrínseco**.

Uma ação ter caído muito de preço não significa necessariamente que ela esteja barata.

É necessário avaliar também aspectos econômicos e financeiros da empresa.

---

# 📝 Perguntas de Revisão

Utilize as perguntas abaixo para verificar sua compreensão sobre o conteúdo.

1. Como a intermediação financeira realizada pelas instituições do SFN ajuda a equilibrar a relação entre agentes superavitários e deficitários?

2. Qual é o papel da Comissão de Valores Mobiliários (CVM) dentro do Sistema Financeiro Nacional?

3. Qual é a diferença entre as operações realizadas no mercado monetário e os investimentos realizados por pessoas físicas através do Tesouro Direto?

4. O que é o **spread bancário** e quais fatores podem influenciar sua composição?

5. Em uma abertura de capital (**IPO**), qual é a diferença entre uma oferta primária e uma oferta secundária de ações?

6. De que maneira a desvalorização do Real frente ao Dólar pode afetar uma empresa que possui dívidas ou custos denominados em moeda estrangeira?

7. Por que risco e retorno são frequentemente analisados em conjunto nas decisões de investimento?

8. O que é **marcação a mercado** e como mudanças nas taxas de juros podem afetar o preço de um título de renda fixa antes de seu vencimento?

9. Quais são as principais diferenças entre ações ordinárias (**ON**) e ações preferenciais (**PN**)?

---

# 🎯 Resumo dos Conceitos

| Conceito | Ideia principal |
|---|---|
| **SFN** | Conecta agentes que possuem recursos com agentes que necessitam de recursos |
| **CMN** | Define diretrizes para o Sistema Financeiro Nacional |
| **Banco Central** | Atua na execução da política monetária e supervisão do sistema financeiro |
| **CVM** | Regula e fiscaliza o mercado de valores mobiliários |
| **Mercado Monetário** | Operações de curto prazo relacionadas à liquidez da economia |
| **Mercado de Crédito** | Empréstimos e financiamentos para pessoas e empresas |
| **Mercado de Capitais** | Captação e investimento de recursos por meio de valores mobiliários |
| **Mercado Cambial** | Operações envolvendo diferentes moedas |
| **Risco** | Incerteza relacionada aos resultados de um investimento |
| **Retorno** | Ganho ou perda obtido com um investimento |
| **Renda Fixa** | Investimentos com regras de remuneração previamente definidas |
| **Renda Variável** | Investimentos cujo retorno futuro não é conhecido previamente |
| **Ação** | Parcela do capital social de uma empresa |
| **Spread bancário** | Diferença relacionada ao custo de captação e às taxas cobradas no crédito |
| **Marcação a mercado** | Atualização do preço de um ativo de acordo com as condições atuais do mercado |




















