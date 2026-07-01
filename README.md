# 📘 Caderno Temático: Git e GitHub com NotebookLM

## 📖 Contexto

Este projeto foi desenvolvido como parte do desafio da DIO com o objetivo de utilizar o NotebookLM como ferramenta de aprendizagem ativa. O tema escolhido foi **Git e GitHub**, por serem ferramentas essenciais para o controle de versão e colaboração no desenvolvimento de software.

Durante o estudo, foram utilizadas fontes oficiais para compreender os principais conceitos, comandos e fluxos de trabalho, além de explorar a capacidade do NotebookLM de sintetizar informações e responder perguntas de forma contextualizada.

## 🎯 Objetivos

- Compreender a diferença entre Git e GitHub.
- Aprender os principais comandos do Git.
- Entender o funcionamento de branches, merge e pull requests.
- Criar um material de consulta para futuras revisões.
- Explorar o NotebookLM como ferramenta de apoio aos estudos.

## 📚 Fontes utilizadas

As seguintes fontes oficiais foram adicionadas ao NotebookLM:

1. **Git Documentation** – https://git-scm.com/doc
2. **Pro Git Book** – https://git-scm.com/book/en/v2
3. **GitHub Docs** – https://docs.github.com/
4. **GitHub Skills** – https://skills.github.com/

## 🧠 Engenharia de Prompts

Abaixo estão as perguntas estratégicas feitas ao NotebookLM, junto com o que cada uma retornou e os ajustes de refinamento usados durante o processo.

### 1. "O que é Git e qual a diferença entre Git e GitHub?"
O NotebookLM explicou que o Git é um sistema de controle de versões distribuído que atua localmente na máquina do desenvolvedor, cuidando do histórico de alterações, branches e commits. Já o GitHub é a plataforma na nuvem que hospeda repositórios remotos e adiciona uma camada colaborativa por cima do Git, com recursos como Pull Requests, Issues, GitHub Actions e Copilot.

### 2. "Quais são os comandos mais importantes do Git para um desenvolvedor iniciante? Explique cada um com exemplos simples."
A resposta organizou os comandos em quatro grupos: configuração inicial (`git init`, `git clone`), ciclo de alterações (`git status`, `git add`, `git commit`), histórico e branches (`git branch`, `git log`, `git switch`/`git checkout`) e sincronização remota (`git push`, `git pull`), cada um com um exemplo prático de uso no terminal.

### 3. "Explique como funciona o fluxo de trabalho utilizando branches, merge e pull request."
O NotebookLM descreveu o fluxo em cinco etapas: criação de uma branch separada da `main`, desenvolvimento local com commits, push da branch para o GitHub, abertura de um Pull Request para revisão colaborativa (incluindo a resolução de possíveis conflitos de merge) e, por fim, o merge da branch aprovada de volta à `main`.

### 4. "Crie um resumo dos principais conceitos de Git e GitHub em até 300 palavras."
Gerou uma síntese unificando os dois conceitos: Git como motor local de versionamento e GitHub como camada colaborativa na nuvem, citando Pull Requests, Issues/Projects, GitHub Actions, Copilot e GitHub Pages como diferenciais da plataforma.

### 5. "Monte um glossário com os principais termos relacionados a Git e GitHub."
Retornou uma lista separada entre termos do Git (repositório, commit, branch, merge, clone, push, pull, remote, conflito de merge) e termos do GitHub (Pull Request, Issue, GitHub Actions, Copilot, Markdown, Codespaces, GitHub Pages).

### 6. "Crie um quiz com 10 perguntas e respostas para revisar o conteúdo."
O NotebookLM gerou um quiz de revisão cobrindo comandos fundamentais, o fluxo de branches/merge/PR e as ferramentas colaborativas do GitHub, disponibilizado na aba Studio da ferramenta.

### 🔧 Dificuldades e ajustes (troubleshooting)
Durante os testes, algumas respostas iniciais vieram mais genéricas do que o esperado. Para refinar os resultados, foram usadas variações de prompt como:

- *"Explique como se eu fosse um estudante de ADS do primeiro semestre."*
- *"Dê um exemplo prático usando um projeto real."*
- *"Organize a resposta em tópicos."*
- *"Faça uma tabela comparando Git e GitHub."*

Esses ajustes ajudaram a deixar as respostas mais didáticas e aplicáveis, mostrando que a qualidade do prompt influencia diretamente a qualidade da resposta obtida.

## 📝 Miniguia de Estudo (Entrega Final)

### Resumo estruturado

**Git** é um sistema de controle de versões distribuído e de código aberto, que roda localmente na máquina do desenvolvedor. Ele é responsável por rastrear o histórico de alterações do código através de comandos como `git init`, `git add` e `git commit`, além de permitir o uso de branches para desenvolver funcionalidades isoladamente antes de integrá-las ao projeto principal via merge.

**GitHub** é uma plataforma de hospedagem em nuvem que usa o Git como núcleo, permitindo armazenar repositórios remotos e colaborar em equipe. Suas principais ferramentas incluem Pull Requests (para propor, revisar e mesclar código), Issues e Projects (para organizar tarefas), GitHub Actions (automação de CI/CD), GitHub Copilot (sugestões de código com IA) e GitHub Pages (hospedagem de sites estáticos).

Em resumo: o Git cuida do controle técnico e local das versões, enquanto o GitHub expande isso para um ambiente colaborativo e social na nuvem.

### Glossário

| Termo | Categoria | Definição |
|---|---|---|
| Git | Git | Sistema de controle de versões distribuído que gerencia o histórico de alterações localmente. |
| Repositório (Repo) | Git | Local onde os arquivos do projeto e seu histórico de versões são armazenados. |
| Commit | Git | Registro (snapshot) das alterações salvas no histórico do projeto. |
| Branch | Git | Linha de desenvolvimento independente para trabalhar sem afetar o código principal. |
| Merge | Git | Processo de unir as alterações de uma branch em outra. |
| Clone | Git | Cópia local completa de um repositório remoto existente. |
| Push | Git | Envio dos commits locais para um repositório remoto. |
| Pull | Git | Busca e integração automática das alterações de um repositório remoto. |
| Remote | Git | Versão do repositório hospedada em um servidor (ex: GitHub). |
| Conflito de Merge | Git | Ocorre quando o Git não consegue mesclar automaticamente alterações concorrentes. |
| Pull Request (PR) | GitHub | Recurso para propor, revisar e discutir alterações antes de integrá-las ao projeto. |
| Issue | GitHub | Ferramenta para rastrear tarefas, bugs ou dúvidas em um repositório. |
| GitHub Actions | GitHub | Serviço de automação de fluxos de trabalho (CI/CD). |
| GitHub Copilot | GitHub | Assistente de IA que sugere código em tempo real. |
| Markdown | GitHub | Linguagem de marcação leve usada para formatar arquivos como o README. |
| Codespaces | GitHub | Ambiente de desenvolvimento completo rodando na nuvem. |
| GitHub Pages | GitHub | Serviço de hospedagem de sites estáticos a partir de repositórios. |

### Prompts reutilizáveis para revisão futura

Estes prompts podem ser reaplicados no NotebookLM (ou em qualquer LLM) sempre que for necessário revisar o tema:

- "Explique [conceito] como se eu fosse um estudante de ADS do primeiro semestre."
- "Dê um exemplo prático de [comando/fluxo] usando um projeto real."
- "Organize os principais comandos de Git em uma tabela com nome, função e exemplo."
- "Faça uma tabela comparando Git e GitHub em termos de funcionalidade, local de operação e uso principal."
- "Crie um quiz de 10 perguntas sobre [tema] para revisão rápida."
- "Quais são os erros mais comuns de iniciantes ao usar Git/GitHub e como evitá-los?"

## 🚀 Conclusão

O uso do NotebookLM como ferramenta de estudo ativo permitiu transformar a documentação oficial do Git e do GitHub em um material estruturado, testado por meio de perguntas estratégicas e refinado por iteração de prompts. O resultado é um caderno temático que pode ser usado como referência rápida em revisões futuras.
