# 5. A Evolução Proposta

## 5.1. Proposta

* **Problema:** Ao acessar a aba **Convertor** (`/convertor`), o usuário encontra apenas os campos de valor e moeda seguidos de uma grande área em branco. Como o componente atual depende exclusivamente de taxas cadastradas previamente na aba *Changes*, quando não há taxas salvas (ou antes de digitar um valor), a tela não exibe nenhuma mensagem explicativa nem permite fazer uma conversão rápida avulsa — dando a impressão de que a funcionalidade não foi implementada.
* **Usuário afetado:** Usuários que lidam com mais de uma moeda no dia a dia ou em viagens (representados pela **Persona Mariana** da Etapa 01) e novos usuários explorando o aplicativo.
* **Evidência:**
  * Comportamento observado diretamente na interface em `app.seven23.io/convertor`:
    <img width="1919" height="1077" alt="Captura de tela 2026-12-05 163254" src="https://github.com/user-attachments/assets/368a566c-d2c8-4a15-90ee-170d71b2ed07" />
  * Código-fonte em [`src/app/components/Convertor.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/Convertor.js) (linhas 136–159), onde a tabela só renderiza itens se houver taxas prévias em `state.changes`, sem nenhum estado vazio (*empty state*) ou opção de cotação manual direta.
* **Solução proposta:** Melhorar a tela do **Convertor** adicionando mensagens claras de orientação (*empty states*), atalho para a tela de câmbios (`/changes`) e um modo simples de **conversão rápida com cotação manual** na própria tela (selecionando moeda de destino e taxa do dia), além de exibir a taxa aplicada no cálculo.
* **Benefício esperado:** Tornar o conversor intuitivo e útil imediatamente, mesmo para quem ainda não cadastrou histórico na aba *Changes*, eliminando a sensação de tela quebrada ou incompleta.
* **Prioridade:** **Média-Alta** — resolve um problema claro de usabilidade em uma funcionalidade já exposta no menu principal, com baixo custo e baixo risco de implementação.

---

## 5.2. Produto Mínimo Viável (MVP)

* **O que será desenvolvido:**
  1. **Mensagens de orientação (Empty State):** Exibir um aviso claro quando nenhum valor for digitado ou quando não houver taxas cadastradas para a moeda escolhida (com link rápido para a aba *Changes*).
  2. **Simulador de conversão rápida na tela:** Permitir que o usuário informe manualmente uma moeda de destino e uma taxa de câmbio simples na própria página do `Convertor` para ver o valor convertido na hora, mostrando também a proporção usada (ex.: `1 BRL = 0.20 USD`).
* **Qual valor será entregue:** O usuário passa a entender imediatamente como o conversor funciona e consegue simular conversões rápidas sem precisar sair da tela ou cadastrar registros permanentes antes.
* **O que ficará fora do MVP:**
  * Busca automática de cotações em tempo real via APIs externas na internet;
  * Salvamento automático da simulação no histórico do banco de dados;
  * Gráficos de variação cambial.
* **Justificativa das escolhas:** Manter a cotação manual preserva os dois princípios centrais do Seven23: funcionamento **100% offline** e **privacidade total** (sem enviar requisições externas com dados do usuário para serviços de terceiros). Além disso, focar apenas na camada visual mantém a mudança simples, segura e isolada.

---

## 5.3. Análise de Impacto

* **Componentes e Classes:** Impacto concentrado no componente [`src/app/components/Convertor.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/Convertor.js) (e pequenos ajustes visuais opcionais em `Convertor.scss`).
* **Pacotes e Módulos:** Apenas o módulo de componentes de interface (`src/app/components/`), reutilizando componentes visuais já existentes do Material-UI (`@mui/material`) e o formatador `Amount` (`src/app/components/currency/Amount.js`).
* **Estado (Redux):** Apenas leitura dos estados já existentes (`state.account`, `state.currencies` e `state.changes`), sem criar novos *reducers* ou *actions*.
* **Banco de Dados (`IndexedDB`):** **Nenhum impacto** — a estrutura local em `src/app/storage.js` permanece intacta.
* **APIs e Backend (`seven23_server`):** **Nenhum impacto** — nenhuma rota HTTP ou contrato de sincronização/criptografia é alterado.
* **Interfaces (UI):** A aba `/convertor` ganha avisos explicativos nos estados vazios e campos opcionais para simulação rápida de câmbio, mantendo o padrão visual claro/escuro do sistema.
* **Testes:** Adição de testes automatizados (Jest) validando o cálculo da conversão rápida e as regras do conversor, sem quebrar os testes existentes.
* **Documentação:** Atualização da documentação da intervenção prática no repositório do trabalho (`06-implementacao/` e `README.md`) e descrição detalhada no Pull Request do *fork*.
