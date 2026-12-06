# 2. Como o Software Evoluiu

## 2.1. Acontecimentos Relevantes da Evolução

### Acontecimento 1: Adição de Notas nas Transações (Issue #197 / PR #218 — Release 2.1.0)
* **Descrição:** Evolução funcional no domínio central do sistema. A introdução de um campo opcional de observações (`notes`) nas transações financeiras permitiu que os usuários detalhassem melhor o contexto de seus gastos sem poluir o título principal ou criar categorias excessivas.
* **Evidência:** Pull Request **#218** (vinculado à Issue **#197**) e registrado na seção *Feature* da versão `2.1.0` (11/11/2025) no `CHANGELOG.md`:
<img width="733" height="860" alt="image" src="https://github.com/user-attachments/assets/e693335c-fe7e-45f0-97d8-e19476fa4a1d" />

### Acontecimento 2: Origem da Criptografia Ponta a Ponta (Issue #15)
* **Descrição:** Marco arquitetural que consolidou o princípio de *Privacy by Design* no Seven23, passando a criptografar todos os dados sensíveis diretamente no navegador do cliente antes de qualquer envio para a API de sincronização.
* **Evidência:** Discussão e especificação na **Issue #15** do repositório oficial:
<img width="1531" height="854" alt="Captura de tela 2026-11-16 164956" src="https://github.com/user-attachments/assets/b1f9d9d1-ce10-4b9f-a149-2b88af010ade" />

* No código-fonte, o método `key` utiliza a API nativa do navegador (`crypto.subtle` — Web Crypto API com `SHA-256` e `AES-KW`) para derivar e importar a chave criptográfica a partir da senha do usuário (arquivo [`src/app/encryption.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/encryption.js)):
<img width="816" height="517" alt="Captura de tela 2026-11-16 164729" src="https://github.com/user-attachments/assets/99225c34-d8a4-42a1-86b1-d3a2e30caf5a" />

### Acontecimento 3: Modernização Arquitetural da Camada de Criptografia (Issue #161 / PR #207 — Release 2.1.0)
* **Descrição:** Mudança técnica e arquitetural voltada à redução de dívida técnica e segurança. Com a depreciação da biblioteca antiga de criptografia, o mantenedor planejou e executou a migração completa da camada JWE para a biblioteca moderna `jose` (v6), simplificando o código (75 linhas adicionadas contra 159 removidas) sem quebrar a compatibilidade dos dados já criptografados dos usuários.
* **Evidência 1 — Motivação e Planejamento (Issue #161):** Aberta em 01/04/2024 para remover a dependência depreciada e adotar `panva/jose`, destacando explicitamente a criação prévia de testes automatizados (`encryption.test.js`) como rede de segurança para viabilizar a migração:
<img width="1273" height="762" alt="Captura de tela 2026-12-02 165047" src="https://github.com/user-attachments/assets/fb16705e-c242-4ad9-9d96-3dda3847cf91" />

* **Evidência 2 — Execução no Código (PR #207 / Commit `5d8652e5`):** Concluída em 30/10/2025 e lançada na versão `2.1.0`, removendo `"jose-jwe-jws": "0.1.6"`, atualizando `"jose": "^6.1.0"` no `package.json` e refatorando `src/app/encryption.js`, `src/app/encryption.test.js` e `docs/encryption.md`:
 <img width="1907" height="958" alt="Captura de tela 2026-12-02 165130" src="https://github.com/user-attachments/assets/96d8e4e9-7409-4311-b905-6573ab5c3a4e" />


---

## 2.2. Como o Projeto é Desenvolvido e Práticas Observadas

A inspeção do histórico Git (iniciado em **16/11/2016** no commit `13226eb5`, somando mais de **2.070 commits** até a versão `2.2.1`) e dos arquivos de automação revela um processo de engenharia disciplinado, porém adaptado à realidade de um projeto open source mantido majoritariamente por **um único desenvolvedor principal** (`Sébastien Barbier` responde por ~99% dos commits no `git shortlog`, apoiado pelo `dependabot[bot]` e contribuidores pontuais):

* **Fluxo de Branches e Ambientes (`develop` → `main`):** As novas funcionalidades e correções são desenvolvidas em branches temáticas vinculadas a issues (ex.: `161-migrate-encryption-library`), integradas em `develop` (que publica automaticamente um ambiente de *staging* em `next.seven23.io` via GitHub Pages) e posteriormente promovidas via Pull Request para `main` (ex.: PRs #233 e #244), disparando o deploy de produção. *Evidência:* linhas 61–80 de [`.github/workflows/build.yaml`](https://github.com/sebastienbarbier/seven23/blob/main/.github/workflows/build.yaml).
* **Integração e Entrega Contínua (CI/CD):** Todo `push` aciona o workflow `Build and Deploy` no GitHub Actions, que sobe um container Docker real do backend (`sebastienbarbier/seven23`), compila o bundle Webpack, valida formatação (`npm run format` com Prettier) e análise estática (`npm run lint` com ESLint), executa testes unitários (`npm run test` com Jest) e roda testes ponta a ponta (`Cypress`), salvando vídeos/screenshots em caso de falha. *Evidência:* [`.github/workflows/build.yaml`](https://github.com/sebastienbarbier/seven23/blob/main/.github/workflows/build.yaml).
* **Padronização de Código e Versionamento:** Uso de *hooks* de pré-commit com **Husky** e `pretty-quick` (`package.json`, linhas 25–29), **Versionamento Semântico (SemVer)** e registro estruturado de mudanças seguindo o padrão *Keep a Changelog* no arquivo [`CHANGELOG.md`](https://github.com/sebastienbarbier/seven23/blob/main/CHANGELOG.md).

---

## 2.3. Relação Crítica com Conceitos de Processos de Software

O Seven23 não segue de forma ortodoxa um único framework prescritivo, mas combina práticas alinhadas a três conceitos estudados na disciplina:

### 1. Desenvolvimento Incremental
* **Relação com o projeto:** O sistema foi construído e evoluído em incrementos funcionais claros. A versão `1.0.0` (06/2022) estabeleceu o núcleo (transações, categorias, offline e sincronização E2EE); a `1.1.x` adicionou gráficos de calendário e melhorias de onboarding; a `1.2.0` introduziu modo desenvolvedor e confirmação de chave criptográfica; a `2.0.0` (01/2024) reformulou a navegação, guia de PWA e campo *cleared*; a `2.1.0` (11/2025) trouxe notas e soma diária; e a `2.2.x` (08/2026) entregou refinamentos de usabilidade e correções em dispositivos móveis.
* **Análise crítica:** A abordagem incremental permitiu manter o software em produção e utilizável por anos enquanto novas capacidades eram acopladas gradualmente. Contudo, por depender da disponibilidade de um único mantenedor, o ritmo entre incrementos varia bastante (há janelas de vários meses entre releases, como entre `2.0.1` em 03/2024 e `2.0.2` em 10/2025), diferentemente de ciclos fixos (*timeboxes*) corporativos.

### 2. Extreme Programming (XP)
* **Relação com o projeto:** Embora não seja uma equipe XP, o projeto adota com rigor diversas **práticas técnicas centrais do XP**:
  * *Integração Contínua:* build e bateria de testes executados automaticamente a cada push no GitHub Actions;
  * *Testes Automatizados em múltiplos níveis:* testes unitários com Jest (ex.: `src/app/encryption.test.js`) e E2E com Cypress;
  * *Refatoração contínua:* commits e PRs dedicados a limpar arquitetura sem alterar comportamento externo (ex.: PR #88 refatorando *settings* com `react-router` e PR #207 migrando para `jose`);
  * *Padrão de código e Releases pequenas:* impostos via ESLint/Prettier/Husky e versões pontuais rápidas (como a `2.2.1` lançada apenas dois dias após a `2.2.0` para corrigir dois bugs de UI mobile).
* **Análise crítica:** Práticas sociais e colaborativas do XP — como **Programação em Par (*Pair Programming*)**, **Propriedade Coletiva do Código** e **Cliente Presente em tempo integral** — **não ocorrem** no Seven23. Como ~99% dos commits pertencem ao criador do projeto, revisões de código em PRs muitas vezes são feitas pelo próprio autor (auto-merge de `develop` para `main`), o que eleva o *bus factor* (risco caso o autor abandone o projeto) e reduz a barreira humana contra regressões que escapem dos testes automatizados.

### 3. Reuso de Software
* **Relação com o projeto:** O Seven23 pratica reuso sistemático tanto em nível de **componentes/bibliotecas** quanto em nível **arquitetural**:
  * Reutiliza bibliotecas consolidadas de código aberto para problemas complexos: `@mui/material` para componentes visuais, `redux` + `redux-persist` para estado local persistente, `d3` para visualização gráfica, `workbox` para cache PWA e `jose` para criptografia JWE;
  * No nível arquitetural, desacopla o frontend (`seven23`) da API REST (`seven23_server`) e empacota ambos em imagens Docker reutilizáveis (inclusive reutilizando a própria imagem Docker do backend dentro do pipeline de CI do frontend em `.github/workflows/build.yaml`, linhas 10–17).
* **Análise crítica:** O reuso permitiu que um único desenvolvedor construísse e mantivesse uma aplicação completa multi-plataforma com criptografia e gráficos avançados. Em contrapartida, gera **alto custo contínuo de manutenção de dependências**: o `CHANGELOG.md` evidencia atualizações constantes de segurança (#58, #117, #133, #202, #228) e **regressões causadas por atualizações de bibliotecas de terceiros**, como o bug #242 na v2.2.1 (*"Restore numeric keyboard on amount fields after Material UI update"*).
