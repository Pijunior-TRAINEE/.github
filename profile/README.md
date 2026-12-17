# Pi Júnior | Trainee de Projetos 2027

**Explore. Investigue. Construa.**

Boas-vindas ao **Trainee de Projetos da Pi Júnior**, empresa júnior do Instituto de Ciências Exatas da Universidade Federal de Minas Gerais (UFMG).

Aqui ficam as trilhas, os desafios e os projetos da sua formação em engenharia de software, dados e inteligência artificial. Mais do que ensinar ferramentas, queremos formar pessoas que investigam problemas, aprendem com autonomia e constroem soluções.

> Não esperamos que você saiba tudo. Esperamos que tenha curiosidade para descobrir.

**Acabou de chegar?** Faça o [nivelamento inicial](#nivelamento-inicial), leia [como entregar](#como-entregar) e comece pela primeira trilha da [jornada](#nossa-jornada).

---

## Nivelamento inicial

Antes da primeira trilha, prepare seu computador com os guias da [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/), a base de conhecimento da Pi Júnior. Você vai voltar a ela durante todo o programa.

> [!IMPORTANT]
> **No Windows, o uso do WSL é obrigatório.** Ele instala um Linux (Ubuntu) dentro do Windows, para que toda a turma trabalhe no mesmo ambiente.
>
> - Comece pela etapa 1 e rode os comandos das etapas seguintes **no terminal do Ubuntu**, não no PowerShell.
> - Nos guias, siga sempre as instruções de **Linux**. A exceção é o VS Code, que é instalado no Windows.
> - Guarde seus projetos em `~/projetos`, dentro do Ubuntu.
>
> Em Linux ou macOS, pule a etapa 1.

Siga a ordem. Se já domina uma etapa, confira apenas a última coluna.

| Etapa | Guia | Pronto quando |
|---|---|---|
| 1 | [WSL](https://pijunior-ufmg.github.io/pi-lib/tools/wsl-windows/) (obrigatório no Windows) | No PowerShell, `wsl --list --verbose` mostra o Ubuntu na versão 2 |
| 2 | [Terminal](https://pijunior-ufmg.github.io/pi-lib/tools/terminal-bash/), até a seção 4.2 | Você cria, move e encontra pastas sem usar o mouse |
| 3 | VS Code: seção 7 do [guia de WSL](https://pijunior-ufmg.github.io/pi-lib/tools/wsl-windows/) no Windows, ou [instalação oficial](https://code.visualstudio.com/docs/setup/setup-overview) nos demais | `code .` abre a pasta atual |
| 4 | [Git](https://pijunior-ufmg.github.io/pi-lib/tools/git/) | `git config --list` mostra seu nome e seu e-mail |
| 5 | [GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/github/) e [chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh) | `ssh -T git@github.com` responde com o seu usuário |
| 6 | **Primeiro Pull Request** no [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino) | Seu PR aparece como **Merged** |
| 7 | [Python com uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/), seções 5 a 7 | `uv --version` mostra a versão instalada |
| 8 | [Docker](https://pijunior-ufmg.github.io/pi-lib/tools/docker/) e [instalação no Ubuntu](https://docs.docker.com/engine/install/ubuntu/) (no macOS, use o [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)) | `docker run hello-world` e `docker compose version` funcionam |

**Está começando a programar?** Leia também [Lógica de Programação](https://pijunior-ufmg.github.io/pi-lib/fundamentos/logica-programacao/) e [Python: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/), e faça os [exercícios de nivelamento](https://pijunior-trainee.github.io/trainee-python/nivelamento/).

Travou na instalação? Isso é comum. Anote o comando e a mensagem de erro, e siga a [escada de ajuda](#como-lidar-com-um-problema).

---

## Nossa jornada

São quatro semanas de fundamentos e duas de projeto final, entre janeiro e o início de março de 2027. A dedicação esperada é de 15 a 25 horas por semana, conforme o seu nível.

| Semana | Trilhas | O que você aprende |
|---|---|---|
| 1 | Nivelamento, Kanban, Git e GitHub | Preparar o ambiente, organizar o trabalho e colaborar em código |
| 2 | Python e SQL | Coletar, validar, guardar e consultar dados |
| 3 | Dados e Web | Analisar dados, criar painéis e entender como a web funciona |
| 4 | IA e Web | Construir e testar uma solução com IA, e conectar sistemas |
| 5 e 6 | Projeto final | Resolver um problema em equipe, do backlog à demonstração |

**Cada pessoa tem um ritmo.** Quem já domina um conteúdo pode adiantar a trilha seguinte, depois de mostrar isso em um desafio curto.

Em algumas sextas-feiras, pequenos grupos recebem um problema novo, sem tutorial nem solução pronta. O que conta é a investigação, inclusive os caminhos que não deram certo.

### Projeto final

A turma se divide em quatro squads. Cada um recebe um backlog e trabalha em uma sprint de 15 dias, com planejamento, reuniões diárias, revisão e retrospectiva. Não há uma solução única: o time precisa investigar, decidir e justificar suas escolhas.

---

## Trilhas

Leia o conteúdo no **site** e use o **repositório** para entregar.

| Trilha | Conteúdo | Acesso |
|---|---|---|
| **Kanban** | Metodologia ágil, Scrum e gestão de tarefas | [Site](https://pijunior-trainee.github.io/trainee-kanban/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-kanban) |
| **Git** | Commits, branches e resolução de conflitos | [Site](https://pijunior-trainee.github.io/trainee-git/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-git) |
| **GitHub** | Issues, Pull Requests e revisão de código | [Site](https://pijunior-trainee.github.io/trainee-github/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-github) |
| **Python** | Fundamentos, APIs e validação de dados | [Site](https://pijunior-trainee.github.io/trainee-python/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-python) |
| **SQL** | Consultas, modelagem e integração com Python | [Site](https://pijunior-trainee.github.io/trainee-SQL/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-SQL) |
| **Dados** | Pandas, visualização, base de estatística e Streamlit | [Site](https://pijunior-trainee.github.io/trainee-dados/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-dados) |
| **Web** | HTTP, APIs, servidores e webhooks | Em breve |
| **IA** | Fundamentos de LLM, arquitetura e testes | Em breve |
| **Projeto final** | Repositório base e backlog do squad | Em breve |

### Quer ir além?

As trilhas cobrem os fundamentos. O aprofundamento fica na [Pi lib](https://pijunior-ufmg.github.io/pi-lib/), que terá percursos para três perfis: **IA**, **Dados** e **Web**.

---

## Como entregar

1. Faça um **fork** do repositório da trilha. Se ainda não fez isso, pratique antes no [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino) ou veja [como criar um fork](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo).
2. Clone o seu fork e crie uma **branch** para a entrega.
3. Trabalhe apenas na sua pasta, dentro de `entregas/`.
4. Abra um **Pull Request** para a `main` do repositório oficial.
5. Responda à revisão e faça os ajustes pedidos.

O caminho exato da pasta e o nome da branch estão em cada módulo.

> [!WARNING]
> Os repositórios são públicos. Nunca envie senhas, chaves de API, arquivos `.env` ou dados pessoais.

---

## Como aprendemos

Cada módulo traz o essencial, boas referências e um **desafio aberto**, com pistas em vez de passo a passo. No fim, você registra em uma nota curta o que fez, o que deu errado e o que descobriu.

### Como lidar com um problema?

Siga esta escada, na ordem, e anote o que já tentou:

1. Consulte a documentação oficial.
2. Pesquise na web e nas issues do projeto.
3. Use IA como tutora: peça explicações, confira as respostas e conte na nota como usou.
4. Converse com seus colegas.
5. Procure seu mentor.

Resolver um problema é importante. Saber explicar como ele foi resolvido vale tanto quanto.

### O que avaliamos

| Competência | Como ela aparece |
|---|---|
| **Autonomia** | Você pesquisa, testa e faz boas perguntas |
| **Qualidade técnica** | Outra pessoa consegue ler e rodar o seu código |
| **Comunicação** | Suas notas e demonstrações são claras |
| **Colaboração** | Você revisa, ajuda e mantém o trabalho visível para o time |

---

**Este espaço foi feito para ser explorado.** Faça perguntas, teste hipóteses e compartilhe o que descobrir.

Seja bem-vindo(a) à equipe de Projetos!

**Pi Júnior · UFMG · 2027**
