# 1. O que é o Software?

## 1.1. Definição Geral
O **Seven23** é um aplicativo web (PWA) de gerenciamento de finanças pessoais de código aberto, projetado para registrar despesas e receitas de forma totalmente manual e privada.

* **Problema que o software resolve:** A falta de privacidade em aplicativos financeiros tradicionais, que frequentemente exigem conexão bancária automática e utilizam ou vendem dados sensíveis dos usuários. O Seven23 resolve isso operando sob o princípio de *Privacy by Design*, permitindo uso offline sem conta ou sincronização com criptografia de ponta a ponta (E2EE), garantindo que apenas o usuário tenha acesso aos dados reais de suas transações.
  * *Evidência:* Descrito no parágrafo introdutório do `README.md` oficial do repositório:
   <img width="864" height="388" alt="image" src="https://github.com/user-attachments/assets/c2e00cde-dba8-4bc3-8f60-d25e535d726a" />

* **Público-alvo:** Indivíduos preocupados com a privacidade de seus dados digitais, defensores do código aberto e pessoas que desejam controle estrito e consciente sobre seu orçamento pessoal sem rastreamento de terceiros.
* **Principais Usuários:** Trabalhadores independentes, nômades digitais/viajantes que lidam com múltiplas moedas, estudantes universitários gerenciando orçamentos limitados e entusiastas de tecnologia que preferem hospedar seus próprios serviços (*self-hosting*).
* **Principais Funcionalidades:**
  * Registro manual de transações (despesas, receitas e transações recorrentes), incluindo campo de notas/observações e marcação de compensação (*cleared*).
  * Categorização customizável de gastos e busca textual de transações.
  * Funcionamento *offline-first* (PWA sem necessidade obrigatória de conta) e sincronização multi-dispositivo opcional com criptografia de ponta a ponta (E2EE).
  * Suporte a múltiplas contas, múltiplas moedas com taxas de câmbio customizáveis, *dashboard* com gráficos/tendências e importação/exportação em JSON.
  * *Evidência:* Documentado no `README.md` (linhas 5–15) e detalhado na lista oficial de funcionalidades da release `1.0.0` e `2.1.0` no arquivo [`CHANGELOG.md`](https://github.com/sebastienbarbier/seven23/blob/main/CHANGELOG.md) do repositório (`List transactions, categories, and exchange rates`, `Offline enabled`, `Multi device sync with end-to-end encryption`, `Multiple accounts`, `Dashboard view with trends and summaries`, `Import/Export your data as JSON`, `Notes`).

## 1.2. Aspectos Técnicos
* **Tecnologias utilizadas:** O sistema adota uma arquitetura cliente-servidor desacoplada em dois repositórios oficiais:
  * **Frontend / Webapp (`sebastienbarbier/seven23` — repositório foco desta análise):** Construído em **JavaScript (ES6+)** com **React 19**, gerenciamento de estado via **Redux** (`react-redux`, `redux-thunk`, `redux-persist`), interface com **Material-UI (`@mui/material`)**, visualização de dados com **D3.js**, suporte *offline*/PWA via **Workbox**, empacotamento com **Webpack 5**, criptografia cliente com **Web Crypto API / `jose`**, além de testes automatizados com **Jest** (unitários) e **Cypress** (E2E).
    * *Evidência (Frontend):* Comprovado pelo arquivo [`package.json`](https://github.com/sebastienbarbier/seven23/blob/main/package.json) na raiz do repositório `seven23` e pelos scripts de build/teste configurados em `.github/workflows/build.yaml`.
  * **Backend / Servidor de Sincronização (`sebastienbarbier/seven23_server` — repositório complementar referenciado no `README.md`):** Construído em **Python** utilizando **Django** e **Django REST Framework** para fornecer a API REST de sincronização e backup de dados criptografados, distribuído também via **Docker**.
    * *Evidência (Backend):* Referenciado na linha 15 do `README.md` do `seven23` e comprovado pelo arquivo `requirements.txt` do repositório `seven23_server`, que lista o `Django` como dependência principal:
    <img width="1919" height="953" alt="image" src="https://github.com/user-attachments/assets/a465e521-779f-457d-8dee-ed9407c52383" />

* **Licença:** **MIT License** (Copyright (c) 2019 `sebastienbarbier`), licença permissiva de software livre que permite uso, cópia, modificação e distribuição desde que mantido o aviso de direitos autorais.
  * *Evidência:* Arquivo [`LICENSE`](https://github.com/sebastienbarbier/seven23/blob/main/LICENSE) na raiz do repositório:
   <img width="921" height="500" alt="image" src="https://github.com/user-attachments/assets/c27e7c65-2fed-49b2-886c-04d595cdcb22" />

* **Versão/Release analisada:** Versão **2.2.1**, lançada em **04/08/2026** (commit `b4d962de`, documentada no `package.json` e no `CHANGELOG.md`).
  <img width="1220" height="465" alt="image" src="https://github.com/user-attachments/assets/13986e81-ddb1-40e1-a68f-1438c6daebb6" />

---

## 1.3. Personas e Jobs to Be Done (JTBD)

**Carlos**, 45 anos.
* Perfil: Trabalhador que prefere anotar manualmente cada gasto para manter total consciência e domínio sobre o orçamento.
* Comportamento:
Não confia em aplicativos bancários com sincronização automática, pois costumam falhar na categorização e expõem dados sensíveis.
Prefere o ato consciente de digitar cada compra para evitar gastos por impulso.
* Uso no Seven23: Utiliza a plataforma como um "caderninho digital" privado, seguro e organizado por categorias simples, sem distrações ou propagandas.
* **Jobs to Be Done:**
  *Quando* eu realizo uma compra no meu dia a dia, *quero* registrar esse gasto manualmente em um ambiente privado e sem sincronização bancária automática, *para que* eu mantenha total consciência sobre meus gastos e evite que meus dados sejam expostos.

**Mariana**, 22 anos.
* Perfil: Pessoa que lida rotineiramente com diferentes moedas (seja em viagens, compras internacionais ou trabalhos freelancer) e precisa de clareza em seus saldos.
* Comportamento:
Sofre com conversores automáticos imprecisos em ferramentas tradicionais.
Precisa registrar transações estrangeiras aplicando a taxa de câmbio real e exata do dia da compra.
* Uso no Seven23: Aproveita o suporte a múltiplas moedas para gerenciar fluxos financeiros complexos e consolidar diferentes saldos em um único painel seguro.
* **Jobs to Be Done:**
  *Quando* eu realizo transações em moedas estrangeiras, *quero* registrar o valor na moeda original aplicando a taxa de câmbio exata do dia, *para que* eu tenha um painel consolidado e preciso do meu saldo real, sem depender de conversores automáticos falhos.