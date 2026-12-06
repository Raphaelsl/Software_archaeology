# Trabalho Prático: Software_archaeology

**Disciplina:** CSI412 - Engenharia de Software I  
**Instituição:** Universidade Federal de Ouro Preto (UFOP) - ICEA  

## Integrantes
* Raphael Sousa Lameira
* Ana Beatriz da Silva

## Software Analisado
**Seven23** - Um gerenciador de despesas pessoais de código aberto focado em privacidade, com sincronização e criptografia de ponta a ponta.

* **Link para o projeto original:** [https://github.com/sebastienbarbier/seven23](https://github.com/sebastienbarbier/seven23)
  <img width="1174" height="584" alt="image" src="https://github.com/user-attachments/assets/b3f80f05-c456-484c-aa5e-1f982ea3e1cd" />


## Objetivo do Trabalho
O objetivo deste projeto é investigar, compreender e evoluir um software livre existente, simulando a atuação de um engenheiro de software diante de um sistema real. A investigação baseia-se na coleta de evidências do repositório (código-fonte, issues, commits e documentação) para mapear o processo de desenvolvimento, reconstruir os requisitos do sistema e modelar sua arquitetura em UML. Ao final, a equipe deve justificar e implementar experimentalmente uma proposta de melhoria que agregue valor ao projeto original.

## Resumo da Proposta de Evolução
Ao investigar a interface da aplicação (`/convertor`), identificamos que a aba **Convertor** apresentava uma área em branco sem qualquer orientação quando não havia taxas cadastradas previamente em *Changes*, dando a impressão de funcionalidade inacabada. Como evolução experimental (MVP), implementamos avisos explicativos de estado vazio (*empty states*) com atalho para `/changes`, exibição da taxa unitária aplicada e um **simulador rápido de conversão manual** na própria tela (100% *offline*, preservando a privacidade do sistema), acompanhado de testes unitários automatizados.

* **Fork com a implementação:** [https://github.com/Raphaelsl/seven23](https://github.com/Raphaelsl/seven23)
* **Pull Request da intervenção:** [https://github.com/Raphaelsl/seven23/pull/1](https://github.com/Raphaelsl/seven23/pull/1)

## Instruções para Executar a Intervenção

Pré-requisito: **Node.js (v20 ou v24)** e **npm**.

```bash
# 1. Clonar o fork e acessar a branch do MVP
git clone https://github.com/Raphaelsl/seven23.git
cd seven23
git checkout feat/convertor-mvp

# 2. Instalar as dependências
npm install

# 3. Executar os testes unitários do conversor
npx jest src/app/utils/convertor.test.js --coverage

# 4. Iniciar a aplicação localmente
npm start
```
Após iniciar, acesse `http://localhost:3000`, crie uma conta local e navegue até a aba **Convertor** no menu lateral.

## Estrutura do Repositório
A documentação e os artefatos gerados estão organizados nos seguintes diretórios:

* `01-discovery/`: Problema resolvido, personas, tecnologias e licença.
* `02-processo/`: Histórico de evolução e relação com modelos de processo.
* `03-requisitos/`: Requisitos funcionais, não funcionais e histórias de usuário.
* `04-uml/`: Modelagem do sistema (Contexto, Classes, Pacotes, Atividades e Sequência).
* `05-evolucao/`: Proposta de intervenção, MVP e análise de impacto.
* `06-implementacao/`: Código da intervenção prática e pull request.
* `07-etica/`: Análise de responsabilidade e questões éticas do software.
* `08-ia/`: Registro de prompts, ferramentas de IA utilizadas e validação de informações.