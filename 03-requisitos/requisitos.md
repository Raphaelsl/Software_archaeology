# 3. Requisitos do Software

A partir da investigação do código-fonte, da suíte de testes automatizados, do histórico de *releases* e da interface da aplicação **Seven23**, foram reconstruídos os requisitos funcionais e não funcionais centrais do sistema, acompanhados de suas respectivas evidências verificáveis.

---

## 3.1. Requisitos Funcionais (RF)

### RF01 — Gestão Manual de Transações Financeiras (Simples e Recorrentes)
* **Descrição:** O sistema deve permitir que o usuário cadastre, edite, duplique e exclua manualmente transações de receita (*income*) e despesa (*expense*), informando nome, valor, data, moeda, categoria, observações opcionais (`notes`), status de compensação (`isPending` / *cleared*) e regras de recorrência automática (limitadas a até 365 ocorrências).
* **Evidências no projeto:**
  * **Código-fonte (UI e Validação):** Componente [`src/app/components/transactions/TransactionForm.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/transactions/TransactionForm.js) 
  * **Testes Unitários:** Suíte [`src/app/utils/transaction.test.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/utils/transaction.test.js), que valida a geração de recorrências (`generateRecurrences`) e a filtragem de transações pendentes (`filteringPendingsFunction`).
  * **Histórico de Evolução:** Adição do campo *cleared* na `v2.0.0` (#110) e do campo *Notes* na `v2.1.0` (#197 / PR #218), registrados no [`CHANGELOG.md`](https://github.com/sebastienbarbier/seven23/blob/main/CHANGELOG.md).
  ![](image.png)

### RF02 — Suporte a Múltiplas Moedas e Registro Manual de Taxas de Câmbio
* **Descrição:** O sistema deve permitir associar múltiplas moedas a uma conta e registrar operações manuais de câmbio (informando valor/moeda de origem e valor/moeda de destino em uma data específica), calculando e convertendo os saldos consolidados a partir das taxas informadas pelo próprio usuário.
* **Evidências no projeto:**
  * **Código-fonte:** Componente [`src/app/components/changes/ChangeForm.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/changes/ChangeForm.js) (manipulação de `local_amount`, `local_currency`, `new_amount` e `new_currency` nas linhas 31–42), utilitário de cadeia de conversão [`src/app/utils/change.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/utils/change.js) (`getChangeChain`) e conversor [`src/app/components/Convertor.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/Convertor.js).
  * **Testes Unitários:** Arquivo [`src/app/utils/currency.test.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/utils/currency.test.js).
  ![alt text](image-2.png)

### RF03 — Organização Hierárquica por Categorias e Busca/Filtragem
* **Descrição:** O sistema deve permitir criar, editar, excluir logicamente (com possibilidade de restauração) categorias e subcategorias hierárquicas (`parent`), além de filtrar e pesquisar transações por categoria, intervalo de datas, status pendente ou termo textual.
* **Evidências no projeto:**
  * **Código-fonte:** Componentes [`src/app/components/Categories.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/Categories.js), [`src/app/components/categories/CategoryForm.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/categories/CategoryForm.js) e tela de busca [`src/app/components/Search.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/Search.js).
  * **Testes Unitários:** Testes `filteringCategoryFunction` e `filteringDateFunction` em [`src/app/utils/transaction.test.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/utils/transaction.test.js) 
  ![alt text](image-3.png)

### RF04 — Portabilidade de Dados via Importação e Exportação em JSON
* **Descrição:** O sistema deve permitir exportar integralmente os dados de uma conta (transações, categorias, câmbios e metadados da conta) em um arquivo `.json` legível e importar arquivos `.json` para restaurar ou migrar contas (em modo apenas local no dispositivo ou sincronizado com servidor).
* **Evidências no projeto:**
  * **Código-fonte:** Função `_export` em [`src/app/components/settings/ImportExportSettings.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/settings/ImportExportSettings.js) ( gera o download `<nome da conta> YYYY-MM-DD HH_mm_ss.json`), componente [`src/app/components/settings/accounts/ImportAccount.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/settings/accounts/ImportAccount.js) e métodos `export` / `import` / `migrate` em [`src/app/actions/AccountsActions.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/actions/AccountsActions.js) 

---

## 3.2. Requisitos Não Funcionais (RNF)

### RNF01 — Segurança e Privacidade (Criptografia Ponta a Ponta no Cliente)
* **Categoria:** Segurança / Privacidade.
* **Descrição:** Quando a sincronização em nuvem estiver ativa, todos os atributos sensíveis de transações, categorias, câmbios e preferências devem ser criptografados no navegador do usuário antes do envio HTTP e descriptografados apenas localmente, utilizando derivação `SHA-256`, empacotamento `AES-KW` (`A256KW`) via Web Crypto API nativa e tokens JWE (`jose`), impedindo que o servidor tenha acesso aos dados em texto claro.
* **Evidências no projeto:**
  * **Código-fonte e Documentação:** Módulo [`src/app/encryption.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/encryption.js) , documentação arquitetural [`docs/encryption.md`](https://github.com/sebastienbarbier/seven23/blob/main/docs/encryption.md) e suíte de testes [`src/app/encryption.test.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/encryption.test.js).

### RNF02 — Disponibilidade *Offline-First* (PWA e Persistência Local)
* **Categoria:** Disponibilidade / Confiabilidade.
* **Descrição:** A aplicação deve funcionar integralmente em modo *offline* e sem exigir cadastro em servidor remoto, armazenando os registros financeiros localmente no navegador via `IndexedDB` e realizando o cache dos recursos estáticos via *Service Worker* (Progressive Web App).
* **Evidências no projeto:**
  * **Código-fonte:** Classe `Storage` em [`src/app/storage.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/storage.js) ( criando as *objectStores* `transactions`, `changes` e `categories` com índices no `IndexedDB`), persistência de estado Redux com `redux-persist` em [`src/app/store.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/store.js) e geração do *Service Worker* via `WorkboxPlugin.GenerateSW` em [`webpack-production.config.js`](https://github.com/sebastienbarbier/seven23/blob/main/webpack-production.config.js).

### RNF03 — Desempenho e Responsividade de Interface com *Web Workers*
* **Categoria:** Desempenho / Eficiência.
* **Descrição:** Operações intensivas de CPU e I/O — como criptografia/descriptografia em lote durante a sincronização, varredura do `IndexedDB`, importação recursiva de contas e cálculos estatísticos de gráficos — devem ser executadas de forma assíncrona em *Web Workers* dedicados, evitando o bloqueio da *thread* principal de renderização da UI.
* **Evidências no projeto:**
  * **Código-fonte:** Diretório [`src/app/workers/`](https://github.com/sebastienbarbier/seven23/tree/main/src/app/workers), contendo 5 *workers* especializados: `Transactions.worker.js`, `Statistics.worker.js`, `Categories.worker.js`, `Changes.worker.js` e `Accounts.worker.js`.
  ![](image-1.png)

### RNF04 — Usabilidade Multi-dispositivo e Adaptabilidade Visual
* **Categoria:** Usabilidade / Portabilidade.
* **Descrição:** A interface gráfica deve ser responsiva para uso em smartphones, tablets e desktops, oferecendo alternância entre tema claro e escuro (*Dark Mode*), fechamento intuitivo de gavetas (*drawers*) com tecla `Escape` e acionamento de teclado numérico decimal em dispositivos móveis nos campos monetários.
* **Evidências no projeto:**
  * **Código-fonte e Releases:** Definições de tema em [`src/app/themes/dark.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/themes/dark.js) e [`src/app/themes/light.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/themes/light.js), barra móvel [`src/app/components/layout/MobileTopBar.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/layout/MobileTopBar.js) e melhorias registradas no [`CHANGELOG.md`](https://github.com/sebastienbarbier/seven23/blob/main/CHANGELOG.md) .

---

## 3.3. Histórias de Usuário e Cenários de Teste

### História de Usuário 1 — Registro Manual de Despesa com Observação (Relacionada à Persona Carlos / RF01)
> **Como** usuário que controla meu orçamento manualmente, **quero** registrar uma despesa informando descrição, valor, data, categoria e uma nota explicativa, **para** manter consciência detalhada sobre para onde está indo o meu dinheiro sem depender de integração bancária.

* **Cenário de Teste 1.1: Cadastro válido de despesa manual**
  * **Dado que** estou autenticado em uma conta local ou sincronizada e abro o formulário de nova transação TransactionForm,
  **Quando** seleciono o tipo "Despesa", preencho o nome Feira da semana, o valor 145.50, uma data válida, a moeda da conta, a categoria Alimentação, a nota Verduras e frutas e aciono o botão de salvar,
 **Então** o sistema persiste a transação com valor negativo -145.50 no IndexedDB, fecha o modal sem mensagens de erro e atualiza o saldo e a listagem de transações.

* **Cenário de Teste 1.2: Bloqueio de salvamento por ausência de campos obrigatórios**
  * **Dado que** estou com o formulário de nova transação aberto,
  **Quando** deixo o campo de nome ou de valor em branco e tento salvar a transação,
   **Então** o sistema impede a gravação e exibe a mensagem de validação This field is required nos campos obrigatórios ausentes (conforme implementado em TransactionForm.js).

---

### História de Usuário 2 — Transação com Conversão em Moeda Estrangeira (Relacionada à Persona Mariana / RF02)
> **Como** usuária que realiza gastos e recebe pagamentos em diferentes moedas, **quero** informar manualmente o valor pago na moeda estrangeira e o valor correspondente na moeda de câmbio, **para** visualizar meu saldo consolidado com a cotação exata praticada no dia da operação.

* **Cenário de Teste 2.1: Registro de gasto com câmbio entre moedas distintas**
  * **Dado que** possuo uma conta cuja moeda principal é Real (BRL) com Dólar (USD) habilitado e abro o formulário de transação com a opção de câmbio ativada,
  **Quando** informo uma despesa em USD e defino o valor equivalente convertido na moeda diferente (BRL) para a data da compra,
   **Então** o sistema registra a transação juntamente com a taxa de câmbio associada e recalcula o painel consolidado aplicando a proporção informada.

* **Cenário de Teste 2.2: Tentativa inválida de conversão para a mesma moeda**
  * **Dado que** estou preenchendo uma transação com a opção de conversão de moeda (changeOpen) habilitada,
   **Quando** seleciono como moeda de conversão (changeCurrency) exatamente a mesma moeda principal da transação currency.id == changeCurrency.id e tento salvar,
   **Então** o sistema bloqueia o envio do formulário e exibe o erro Need to be a different currency.

---

### História de Usuário 3 — Sincronização Segura com Criptografia Ponta a Ponta (Relacionada ao RNF01)
> **Como** usuário preocupado com privacidade digital, **quero** sincronizar minhas transações entre diferentes dispositivos utilizando minha chave de criptografia pessoal, **para** ter backup e acesso multi-dispositivo sem que o servidor consiga ler meus dados financeiros.

* **Cenário de Teste 3.1: Sincronização e descriptografia com chave válida**
  * **Dado que** estou conectado a um servidor Seven23 com minha chave criptográfica carregada (Encryption.key) e existem transações remotas cifradas ,
   **Quando** o processo de sincronização (TRANSACTIONS_SYNC_REQUEST) é executado pelo Transactions.worker.js,
   **Então** cada JWE recebido da API é descriptografado localmente no navegador, os registros em texto claro são gravados apenas no IndexedDB local e exibidos na interface.

* **Cenário de Teste 3.2: Falha de descriptografia por chave ausente ou incorreta**
   **Dado que** existem registros criptografados recebidos do servidor durante uma tentativa de leitura/sincronização,
   **Quando** a chave criptográfica não foi informada ou não corresponde à chave utilizada na cifragem original do `blob`,
   **Então** o módulo encryption.js rejeita a operação de descriptografia e o *worker* emite o evento ENCRYPTION_ERROR, impedindo a corrupção dos dados locais e alertando o usuário sobre o problema na chave.

---

### História de Usuário 4 — Exportação e Importação de Backup em JSON (Relacionada ao RF04)
> **Como** usuário que valoriza autonomia sobre meus dados financeiros, **quero** exportar todas as informações da minha conta em um arquivo `.json` e poder reimportá-las quando necessário, **para** manter backups independentes ou migrar facilmente de dispositivo/servidor.

* **Cenário de Teste 4.1: Exportação completa da conta para arquivo JSON**
  * **Dado que** possuo uma conta com transações, categorias e taxas de câmbio cadastradas e acesso a aba Export em `Settings > Import / Export`,
  * **Quando** seleciono a conta desejada e clico para exportar,
  * **Então** o sistema reúne transações, categorias, câmbios e metadados da conta e inicia automaticamente o download do arquivo nomeado no padrão `<Nome da Conta> YYYY-MM-DD HH_mm_ss.json`.

* **Cenário de Teste 4.2: Erro ao importar arquivo JSON com estrutura inválida**
  * **Dado que** acesso a aba *Import* em `Settings > Import / Export`,
  * **Quando** envio na área de *Dropzone* um arquivo `.json` cuja estrutura não corresponde a um backup válido de conta do Seven23,
  * **Então** o *worker* de importação retorna uma exceção, o indicador de carregamento é encerrado e o sistema exibe uma notificação (`Snackbar`) informando a falha ao usuário sem sobrescrever as contas existentes.
