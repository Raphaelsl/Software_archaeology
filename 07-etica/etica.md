# 7. Ética e Responsabilidade na Engenharia de Software

Por lidar diretamente com o orçamento pessoal e hábitos de consumo dos usuários, o **Seven23** envolve decisões técnicas com impacto ético direto. Abaixo são discutidas duas questões reais observadas na arquitetura e no código do projeto.

---

## 7.1. Questão 1: Privacidade Ponta a Ponta vs. Perda Irreversível de Dados
* **Temas relacionados:** Privacidade, Segurança e Uso de Dados.
* **Evidência no projeto:** Documentação oficial [`docs/encryption.md`](https://github.com/sebastienbarbier/seven23/blob/main/docs/encryption.md) (linhas 13–15: *"Forgetting your password will also provoke a lost of the encryption key"*) e módulo de exportação [`src/app/components/settings/ImportExportSettings.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/settings/ImportExportSettings.js).
* **O Problema:** A criptografia de ponta a ponta (E2EE) garante que nem o servidor consiga ler os gastos do usuário. Porém, isso cria um dilema prático: se o usuário esquecer sua senha sem ter guardado o backup da chave criptográfica, **perderá todo o seu histórico financeiro de forma irreversível**, pois não existe "recuperação de dados" pelo suporte. Por outro lado, quando o usuário faz backup exportando em `.json`, os dados saem descriptografados (em texto aberto) para o dispositivo.
* **Responsabilidade do Engenheiro de Software:**
  * Comunicar de forma transparente na interface (sem termos técnicos confusos) que a perda da chave implica perda definitiva dos dados, incentivando o backup seguro da chave (como o projeto faz com alertas de verificação de chave);
  * Alertar o usuário de que arquivos `.json` exportados contêm dados financeiros legíveis e devem ser guardados em local protegido;
  * Manter a integridade ética da arquitetura E2EE, jamais criando "chaves mestras" ocultas (*backdoors*) que quebrem a promessa de privacidade feita ao usuário.

---

## 7.2. Questão 2: Telemetria Automática de Erros vs. Promessa de Privacidade
* **Temas relacionados:** Privacidade, Uso de Dados e Responsabilidade sobre Vulnerabilidades.
* **Evidência no projeto:** Dependência `@sentry/browser` no [`package.json`](https://github.com/sebastienbarbier/seven23/blob/main/package.json) e tela de falha [`src/app/components/errors/BugReport.js`](https://github.com/sebastienbarbier/seven23/blob/main/src/app/components/errors/BugReport.js) (linhas 75–78: *"A report has been send to our bug report platform"*).
* **O Problema:** O Seven23 tem como proposta central não rastrear o usuário. Entretanto, para facilitar a correção de bugs em produção, a aplicação integra o serviço externo **Sentry**, enviando relatórios automaticamente quando ocorre uma exceção não tratada. Em sistemas financeiros, relatórios automáticos de erro mal configurados correm o risco de anexar acidentalmente descrições de compras, saldos, e-mails ou estados da memória sem consentimento explícito do usuário.
* **Responsabilidade do Engenheiro de Software:**
  * Aplicar o princípio de **minimização e sanitização de dados**, garantindo que logs e relatórios de erro nunca enviem payloads financeiros, chaves ou dados pessoais;
  * Ser transparente sobre quais dados técnicos são coletados em caso de falha e permitir que o usuário escolha se deseja enviar relatórios de erro, especialmente em instâncias auto-hospedadas ;
  * Manter monitoramento contínuo de dependências (como observado no uso do `dependabot` no projeto) para corrigir vulnerabilidades rapidamente, mesmo o software sendo distribuído sob licença **MIT** (que isenta garantias legais, mas não afasta o dever ético de cuidado com o usuário).
