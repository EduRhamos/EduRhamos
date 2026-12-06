# Olá, sou o Eduardo! 👋

Estudante de **Análise e Desenvolvimento de Sistemas na FGV** (previsão de conclusão: **jul/2028**), com foco em **Engenharia de Software e Desenvolvimento Backend com Java**.

Antes de migrar para o desenvolvimento, construí vivência prática em ambiente corporativo atuando na implantação de sistemas ERP, análise de fluxos fiscais (NF-e/XML), controle de produção e estoque, suporte técnico de infraestrutura e interface direta entre regras de negócio e com desenvolvedores.

Hoje, uno essa visão prática de operação a uma construção rigorosa de fundamentos em **Java, Orientação a Objetos, Estruturas de Dados, Algoritmos e Bancos de Dados Relacionais**, buscando minha primeira oportunidade de **estágio em Engenharia de Software / Backend**.

---

### ⚙️ Projeto em Destaque

#### 📈 Axiom Matching Engine *(em desenvolvimento)*
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00FF41&background=000000&center=true&vCenter=true&width=680&height=55&lines=%3E+Eduardo+Ramos+%7C+Java+Backend+%26+Estruturas+de+Dados;%3E+Construindo+o+Axiom+Matching+Engine+(CLOB);%3E+ADS+%40+FGV+(2028)+%7C+Em+busca+de+Est%C3%A1gio+em+Tech" alt="Terminal Header" />
</p>

# Olá, sou o Eduardo! 👋

Estudante de **Análise e Desenvolvimento de Sistemas na FGV** (previsão de conclusão: **jul/2028**), com foco em **Engenharia de Software e Desenvolvimento Backend com Java**.

Antes de migrar para o desenvolvimento, construí vivência prática em ambiente corporativo atuando na implantação de sistemas ERP, análise de fluxos fiscais (NF-e/XML), controle de produção e estoque, suporte técnico de infraestrutura e interface direta entre regras de negócio e desenvolvedores.

Hoje, uno essa visão prática de operação a uma construção rigorosa de fundamentos em **Java, Orientação a Objetos, Estruturas de Dados, Algoritmos e Bancos de Dados Relacionais**, buscando minha primeira oportunidade de **estágio em Engenharia de Software / Backend**.

---

### ⚙️ Projeto em Destaque

#### 📈 Axiom Matching Engine *(em desenvolvimento)*

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Constru%C3%A7%C3%A3o-00FF41?style=flat-square)

Motor de casamento de ordens (*Central Limit Order Book*) desenvolvido em **Java puro**, com foco em correção, determinismo e domínio de estruturas de dados:

- **Regras de mercado:** prioridade preço-tempo (*Price-Time Priority*), execuções parciais e totais, cancelamentos e validação de invariantes do livro.
- **Estruturas de dados:** níveis de preço ordenados com `TreeMap` (*bids* e *asks*), indexação de ordens com `HashMap` e fila FIFO com lista duplamente encadeada intrusiva.
- **Precisão e arquitetura:** representação interna em inteiros (`long` em *ticks* e *lots*) com validação decimal via `BigDecimal` na borda, arquitetura hexagonal sem frameworks no core e testes diferenciais contra um modelo de referência.

**Arquitetura alvo do pipeline:**

```mermaid
flowchart LR
  A[Gateway] --> B[Sequenciador]
  B --> C[Journal]
  C --> D[Matching Core<br/>Single Writer]
  D --> E[Eventos Ordenados]
  E --> F[Execution Reports]
  E --> G[Market Data]
```

**Roadmap de implementação:**
- [ ] **Etapa 1:** Regras de mercado, contratos Java (`record` / `enum`) e matriz de validação
- [ ] **Etapa 2:** Modelo de referência e suíte de vetores determinísticos (JUnit 5)
- [ ] **Etapa 3:** Livro principal (`TreeMap` + `HashMap` + lista intrusiva), Limit, FIFO, Cancel e 12 invariantes
- [ ] **Etapa 4:** Semântica completa (IOC, FOK em duas fases, DAY, Post-only, STP, Reduce e Replace)
- [ ] **Fase 2 *(planejado)*:** Journal durável, snapshots, replay, backpressure e benchmarks (JMH)

*(Link do repositório será adicionado assim que a v1 for publicada)*

---

### 🎯 Foco Atual de Estudos

- 🎓 **Graduação:** Análise e Desenvolvimento de Sistemas na **FGV** (conclusão prevista para jul/2028).
- ☕ **Java Core & Engenharia de Software:** aprofundamento linear em POO, memória da JVM, Collections, Exceções, Generics, Clean Code e testes automatizados com JUnit 5.
- 🧠 **Fundamentos de Computação:** Estruturas de Dados, Algoritmos, Análise de Complexidade e Matemática Discreta (complementando a graduação com currículos abertos do MIT e UC Berkeley).
- 🗄️ **Dados & Backend:** modelagem relacional, consultas SQL e preparação para APIs REST com Spring Boot.

---

### 🛠️ Tech Stack

**Linguagens & Banco de Dados**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=java,python,postgresql,mysql" alt="Linguagens e Banco de Dados" />
</a>

**Sistemas, Ferramentas & IDEs**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=linux,bash,git,vim,idea,vscode,postman" alt="Sistemas e Ferramentas" />
</a>

**Em Estudo / Ecossistema Alvo**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=spring,docker,aws" alt="Ecossistema em Estudo" />
</a>

---

### 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=EduRhamos&background=000000&stroke=00FF41&ring=00FF41&fire=00FF41&currStreakNum=00FF41&sideNums=00FF41&currStreakLabel=00FF41&sideLabels=00FF41&dates=00FF41&hide_border=false" alt="GitHub Streak" height="175" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=EduRhamos&layout=compact&bg_color=000000&title_color=00FF41&text_color=00FF41&border_color=00FF41&hide_border=false" alt="Top Languages" height="175" />
</p>

---

### 🌐 Conecte-se Comigo

<a href="https://www.linkedin.com/in/SEU-USUARIO-AQUI" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn do Eduardo" />
</a>
<a href="mailto:SEU-EMAIL-AQUI@gmail.com" target="_blank">
  <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email do Eduardo" />
</a>
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Constru%C3%A7%C3%A3o-00FF41?style=flat-square)

Motor de casamento de ordens (*Central Limit Order Book*) desenvolvido em **Java puro** com foco em correção, determinismo e domínio de estruturas de dados:
- **Regras de mercado:** prioridade preço-tempo (*Price-Time Priority*), execuções parciais e totais, cancelamentos e validação de invariantes do livro.
- **Estruturas de dados:** níveis de preço ordenados com `TreeMap` (*bids* e *asks*), indexação de ordens com `HashMap` e fila FIFO com lista duplamente encadeada intrusiva.
- **Precisão e arquitetura:** representação interna em inteiros (`long` em *ticks* e *lots*) com validação decimal na borda, separação hexagonal do domínio e testes automatizados contra um modelo de referência.

*(Link do repositório será adicionado assim que a v1 estiver publicada)*

---

### 🎯 Foco Atual de Estudos
- 🎓 **Graduação:** Análise e Desenvolvimento de Sistemas na **FGV** (conclusão prevista para jul/2028).
- ☕ **Java Core & Engenharia de Software:** aprofundamento linear em POO, gerenciamento de memória da JVM, Collections, Exceções, Generics, Clean Code e testes com JUnit 5.
- 🧠 **Fundamentos de Computação:** Estruturas de Dados, Algoritmos, Análise de Complexidade e Matemática Discreta (complementando a graduação com materiais abertos do MIT e UC Berkeley).
- 🗄️ **Dados & Backend:** modelagem relacional, consultas SQL e preparação para construção de APIs REST com Spring Boot.

---

### 🛠️ Tech Stack

**Linguagens & Banco de Dados**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=java,python,postgresql,mysql" alt="Linguagens e Banco de Dados" />
</a>

**Sistemas, Ferramentas & IDEs**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=linux,bash,git,vim,idea,vscode,postman" alt="Sistemas e Ferramentas" />
</a>

**Em Estudo / Ecossistema Alvo**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=spring,docker,aws" alt="Ecossistema em Estudo" />
</a>

---

### 🌐 Conecte-se Comigo

<a href="https://www.linkedin.com/in/SEU-USUARIO-AQUI" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn do Eduardo" />
</a>
<a href="mailto:SEU-EMAIL-AQUI@gmail.com" target="_blank">
  <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email do Eduardo" />
</a>
