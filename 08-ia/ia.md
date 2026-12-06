# 8. Uso de Inteligência Artificial

Em conformidade com a Seção 9 do trabalho prático, este documento registra de forma transparente como a IA generativa foi utilizada pela dupla e como todas as informações foram revisadas e validadas diretamente no software real.

---

## 8.1. Ferramenta Utilizada
* **Google Antigravity** (modelo **Gemini 4 Carbon**).

---

## 8.2. Objetivo do Uso
A ferramenta foi utilizada como assistente de apoio ao longo do projeto para:
* Localização rápida de evidências factuais nos arquivos, commits, PRs e testes do repositório;
* Compreensão de trechos específicos do código-fonte do **Seven23**;
* Apoio passo a passo na implementação do código e dos testes unitários do MVP;
* Escrita, padronização e revisão textual da documentação;
* Auxílio na resolução de dúvidas e erros pontuais de execução no terminal e no GitHub.

---

## 8.3. Principais Prompts Utilizados
* Solicitação da estrutura inicial do `README.md` com os dados da dupla e objetivo do trabalho;
* Pedidos para revisar o que já havíamos escrito sobre o projeto e checar se existiam evidências factuais no repositório que confirmassem nossas hipóteses;
* Busca de evidências no código-fonte para fundamentar os requisitos funcionais, não funcionais e questões éticas;
* Pedido para analisar nossa ideia de evolução na aba `Convertor` (identificada ao testar o aplicativo) e verificar a viabilidade de um MVP simples;
* Solicitação de explicação passo a passo do código e dos testes a serem implementados no *fork*, além de suporte com erros de diretório, formatação e abertura de Pull Request.

---

## 8.4. Resultados Utilizados
* Correções técnicas e localização de evidências ao longo das etapas (como a separação entre o frontend `seven23` em React e o backend `seven23_server` em Python/Django, e o mapeamento da migração criptográfica na Issue #161 / PR #207);
* Estruturação objetiva da proposta de evolução e análise de impacto do MVP do conversor;
* Apoio na criação das funções utilitárias (`convertor.js`), da suíte de testes (`convertor.test.js`) e das melhorias visuais em `Convertor.js`.

---

## 8.5. Resultados Descartados
* **Arquivos prontos sem revisão ou textos excessivamente longos:** Descartamos respostas extensas ou complexas demais e optamos por ler, simplificar e editar manualmente cada documento para garantir total compreensão pela dupla;
* **Ideias alternativas de evidências para requisitos:** Foram descartadas referências iniciais (como arquivos de testes E2E que estavam comentados no código original) em favor de evidências ativas verificadas por nós;
* **Outras sugestões de evolução propostas pela IA:** Descartamos sugestões extras (como refatorações internas e correções de bugs técnicos paralelos no componente) que fugiam do escopo simples do MVP do conversor definido pela dupla.

---

## 8.6. Como as Informações Foram Verificadas
Nenhuma resposta da IA foi aceita como evidência por conta própria. Todas as informações foram conferidas pela dupla através de:
1. **Inspeção direta do código clonado localmente:** Leitura manual dos arquivos em `src/app/`, `package.json`, `CHANGELOG.md`, `LICENSE` e `docs/encryption.md`;
2. **Conferência no GitHub oficial (`sebastienbarbier/seven23`):** Verificação direta das issues, commits e *diffs* de Pull Requests, registrando capturas de tela próprias;
3. **Uso prático e testes locais da aplicação:** Uso real do aplicativo em `app.seven23.io` e em `localhost`  para validar o comportamento das telas, gravação das evidências visuais e execução direta dos testes automatizados no terminal .