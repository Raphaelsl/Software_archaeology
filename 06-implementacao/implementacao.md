# 6. Implementação Experimental

A intervenção prática correspondente ao MVP proposto na Etapa 05 foi desenvolvida em um *fork* próprio do repositório oficial do **Seven23**, seguindo o fluxo de engenharia com branch dedicada, testes automatizados, Pull Request e revisão entre os integrantes da dupla.

---

## 6.1. Links da Intervenção no GitHub

* **Repositório próprio (Fork):** [https://github.com/Raphaelsl/seven23](https://github.com/Raphaelsl/seven23)
* **Branch da funcionalidade:** [`feat/convertor-mvp`](https://github.com/Raphaelsl/seven23/tree/feat/convertor-mvp)
* **Commit principal:** [`06555fd0` — *feat(convertor): add empty states and quick manual conversion MVP*](https://github.com/Raphaelsl/seven23/commit/06555fd0)
* **Pull Request (com descrição e revisão):** [Pull Request #1 — `Raphaelsl/seven23#1`](https://github.com/Raphaelsl/seven23/pull/1)

---

## 6.2. Descrição das Alterações Realizadas

Foram criados/modificados 3 arquivos de forma isolada na camada do conversor:

1. **[`src/app/utils/convertor.js`](https://github.com/Raphaelsl/seven23/blob/feat/convertor-mvp/src/app/utils/convertor.js) *(novo)*:** Funções puras para validar entradas numéricas (aceitando ponto ou vírgula), calcular conversões a partir das taxas já salvas na conta e realizar o cálculo da conversão rápida manual.
2. **[`src/app/components/Convertor.js`](https://github.com/Raphaelsl/seven23/blob/feat/convertor-mvp/src/app/components/Convertor.js) *(atualizado)*:**
   * Adição de avisos explicativos (*empty states*) orientando o usuário quando o valor está vazio ou quando não há taxas salvas (incluindo botão de atalho para `/changes`);
   * Exibição da taxa unitária aplicada nas conversões salvas;
   * Inclusão da seção **Quick Manual Conversion**, permitindo escolher uma moeda de destino e informar uma cotação manual para ver o resultado convertido na hora (100% *offline*).
3. **[`src/app/utils/convertor.test.js`](https://github.com/Raphaelsl/seven23/blob/feat/convertor-mvp/src/app/utils/convertor.test.js) *(novo)*:** Suíte de testes unitários com Jest validando as funções do conversor.

---

## 6.3. Testes e Evidências de Funcionamento

### Execução dos Testes Automatizados (Jest)
Suíte `convertor.test.js` aprovada com **100% de cobertura de linhas e funções**:
<img width="699" height="293" alt="Captura de tela 2026-12-05 171028" src="https://github.com/user-attachments/assets/989375b0-fcd2-44e2-8f91-e6be092b6843" />


### Interface da Evolução Implementada
Tela `/convertor` exibindo as mensagens de orientação e o simulador rápido em funcionamento:


https://github.com/user-attachments/assets/47a8647d-33e4-471c-81e5-786d183791ca



---

## 6.4. Revisão Realizada pela Dupla (Code Review)

A revisão de código foi realizada pela integrante **Ana Beatriz da Silva** diretamente no [Pull Request #1](https://github.com/Raphaelsl/seven23/pull/1), verificando a clareza dos avisos na interface, o isolamento da mudança e a cobertura dos testes unitários.

