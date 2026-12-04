# 4. Diagramas

### 4.1 Diagrama de Contexto 
<img width="1239" height="1600" alt="image" src="https://github.com/user-attachments/assets/79c3a9a3-b1e7-4d78-a922-9e3f521c6ce6" />

### 4.2 Diagrama de Classes
<img width="1600" height="919" alt="image" src="https://github.com/user-attachments/assets/efd258ac-3c0f-44a9-b24a-91af1679447d" />

### 4.3 Diagrama de Pacotes
<img width="1600" height="341" alt="image" src="https://github.com/user-attachments/assets/1234b243-5206-4c8a-ad9f-dcb12ed698ec" />

### 4.4 Diagrama de Atividades
<img width="323" height="1600" alt="image" src="https://github.com/user-attachments/assets/3c1167bf-3e51-4b5f-a6a9-ad1422a162a2" />

### 4.5 Diagrama de Sequência
<img width="1600" height="637" alt="image" src="https://github.com/user-attachments/assets/9cb94a9f-c34d-49c9-af23-e4e8099411e7" />

# 4.6 Correspondências

* A classe **Transaction** (e o tratamento de transações, filtros e recorrências) corresponde ao arquivo *src/app/utils/transaction.js* (com funções como *filteringCategoryFunction*, *filteringDateFunction*, *filteringPendingsFunction* e *generateRecurrences*), ao worker *src/app/workers/Transactions.worker.js* e ao reducer *src/app/reducers/transactions.reducer.js*.
  
* A classe **Category** (e a classificação/filtragem de transações por categoria) corresponde ao worker *src/app/workers/Categories.worker.js*, ao reducer *src/app/reducers/categories.reducer.js* e à função *filteringCategoryFunction* em *src/app/utils/transaction.js*.

* A classe **CurrencyConfig** (e a formatação de valores monetários com moeda/símbolo e configuração de moedas) corresponde ao arquivo *src/app/utils/currency.js* (com a função *amountWithCurrencyToString*) e ao reducer *src/app/reducers/currencies.reducer.js*.

* O pacote **Estado e Domínio** (Redux) e a linha de vida **Estado** (Redux) correspondem aos arquivos de reducers em *src/app/reducers/* (como *state.reducer.js*, *app.reducer.js*, *transactions.reducer.js*, *categories.reducer.js*, *currencies.reducer.js* e *sync.reducer.js*) e ao ponto de entrada *src/app/app.js*.

* O pacote **Interface e Navegação** (React / Material-UI) e a linha de vida **Interface** (React / MUI) correspondem às pastas *src/app/components/*, *src/app/themes/*, *src/www/ (html/, images/, styles/)* e ao utilitário de modo *standalone/PWA* em *src/app/utils/isStandAlone.js*.

* O componente **seven23_server** e o **fluxo de sincronização/comunicação** correspondem ao arquivo *src/app/utils/url.js*, aos reducers *src/app/reducers/server.reducer.js* e *src/app/reducers/sync.reducer.js*, aos workers em *src/app/workers/* (como *Changes.worker.js* e *Transactions.worker.js*) e ao repositório *backend seven23_server*.

* O elemento **CryptoVault / atividade "Cifrar payload no cliente (E2EE)"** representa a responsabilidade de criptografia no cliente antes da sincronização (referenciada nos testes de criptografia em *src/app/utils/isStandAlone.test.js*, a ser apontada no arquivo específico de criptografia do projeto após a conferência na base de código).



