# 🛡️ Miniguia de Estudos: DevSecOps e Segurança na Nuvem

> **Desafio de Projeto DIO:** Aprendizagem Ativa e Curadoria de Conhecimento com NotebookLM e IA Generativa.

---

## 📌 1. Contexto e Objetivos

O objetivo deste projeto é explorar o paradigma **DevSecOps** e as melhores práticas de **Segurança na Nuvem (Cloud Security)**, utilizando a inteligência artificial do **NotebookLM** como ferramenta de síntese, análise crítica e organização do conhecimento.

### Objetivos de Aprendizagem:
* Compreender a integração de práticas de segurança no pipeline CI/CD (Shift-Left Security).
* Mapear os principais riscos de segurança em ambientes de integração e entrega contínua (OWASP CI/CD).
* Consolidar os conceitos fundamentais em um miniguia prático de estudo e revisão.

---

## 📚 2. Curadoria de Fontes

Para alimentar o caderno temático no NotebookLM, foram selecionadas 4 fontes públicas e de referência técnica na indústria:

1. **OWASP Top 10 CI/CD Security Risks** — Mapeamento dos principais riscos em ambientes de integração e entrega contínuas.
   * [Link Oficial](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
2. **GitLab DevSecOps Fundamentals Guide** — Conceitos fundamentais e implementação prática do modelo DevSecOps.
   * [Link Oficial](https://about.gitlab.com/topics/devsecops/)
3. **CISA Cloud Security Technical Reference Architecture** — Diretrizes de arquitetura para adoção segura de nuvem.
   * [Link Oficial](https://www.cisa.gov/resources-tools/resources/cloud-security-technical-reference-architecture)
4. **NIST SP 800-204** — Estratégias de segurança para arquiteturas baseadas em microserviços e containers.
   * [Link Oficial](https://csrc.nist.gov/pubs/sp/800/204/final)

---

## 🧪 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta seção, documentou-se o processo de refinamento das perguntas para extrair o máximo de precisão da IA a partir das fontes fornecidas.

### 🔬 Teste 1: Síntese de Riscos
* **Prompt Inicial (Genérico):** *"Quais são os riscos no CI/CD?"*
* **Resultado Obtido:** Resposta vaga, misturando conceitos genéricos de TI com segurança.
* **Ajuste/Prompt Refinado:** *"Com base no documento do OWASP fornecido, liste os 3 principais riscos em ambientes CI/CD, explicando o impacto de cada um e como mitigá-los."*
* **Aprendizado:** Prompts delimitados pela fonte evitam alucinações e trazem diretrizes aplicáveis.

### 🔬 Teste 2: Comparação de Conceitos (DevOps vs. DevSecOps)
* **Prompt Inicial:** *"O que muda no DevSecOps?"*
* **Resultado Obtido:** Texto longo focado apenas na cultura organizacional, ignorando ferramentas técnicas.
* **Ajuste/Prompt Refinado:** *"Compare a abordagem DevOps tradicional com a abordagem DevSecOps sob duas perspectivas: 1) Mudança Cultural e 2) Ferramentas automatizadas na esteira de código."*
* **Aprendizado:** Estruturar o formato desejado (em tópicos ou matriz) força a IA a entregar análises mais profundas e organizadas.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 🚀 Resumo Estruturado: Pilares do DevSecOps

1. **Shift-Left Security:** A prática de mover os testes e validações de segurança para o início do ciclo de desenvolvimento de software (SDLC), reduzindo drasticamente o custo de correção de vulnerabilidades.
2. **Automação de Segurança na Esteira (CI/CD):**
   * **SAST (Static Application Security Testing):** Análise do código-fonte antes da execução.
   * **DAST (Dynamic Application Security Testing):** Teste da aplicação em tempo de execução.
   * **SCA (Software Composition Analysis):** Verificação de vulnerabilidades em dependências e bibliotecas open-source.
3. **Princípio do Menor Privilégio (PoLP):** Restrição de permissões de acesso em pipelines e ambientes de nuvem ao estritamente necessário para cada função ou serviço.

---

### 📚 Glossário de Conceitos Fundamentais

| Termo | Definição |
| :--- | :--- |
| **Shift-Left** | Estratégia de antecipar a segurança para as fases iniciais do desenvolvimento. |
| **CI/CD** | *Continuous Integration / Continuous Deployment* (Integração e Entrega Contínuas). |
| **SAST** | Teste estático de segurança no código-fonte. |
| **DAST** | Teste dinâmico de segurança simulando ataques na aplicação rodando. |
| **SCA** | Análise de componentes e bibliotecas de terceiros para identificar falhas conhecidas (CVEs). |
| **Hardening** | Processo de mapear e eliminar potenciais pontos de vulnerabilidade em sistemas e infraestruturas. |

---

### 🔁 Prompts Reutilizáveis para Revisão

Você pode utilizar estes prompts no NotebookLM para futuras revisões sobre o tema:

1. **Simulado de Questões:**
   > *"Crie 5 perguntas de múltipla escolha com gabarito comentado sobre SAST, DAST e SCA com base nas fontes carregadas."*

2. **Estudo de Caso Prático:**
   > *"Com base nos guias da CISA e NIST, apresente um cenário real de falha de segurança na nuvem e proponha um plano de ação para correção."*

3. **Checklist Prático:**
   > *"Gere um checklist com 5 itens essenciais de segurança para validar antes de realizar o deploy de um container em produção."*

---

## 🛠️ Ferramentas Utilizadas
* **NotebookLM** (Google) para curadoria e interação com documentos.
* **GitHub** para documentação do projeto e gestão de portfólio.
