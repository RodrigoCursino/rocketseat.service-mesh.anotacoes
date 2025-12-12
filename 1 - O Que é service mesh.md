# 🧠 **Anotações – Introdução a Service Mesh**

## 🎯 **Contexto do módulo**

* Após finalizar o módulo de **Observabilidade**, inicia-se agora o módulo de **Service Mesh**.
* Conteúdo **mais avançado** visto até o momento.
* Tem **forte relação com Kubernetes** e com conceitos já estudados no módulo de Kubernetes.
* O objetivo será:

  * Entender conceitos teóricos;
  * Criar um cluster Kubernetes do zero;
  * Deployar aplicações para testar o Service Mesh.

---

# 🕸️ **O que é Service Mesh?**

## 📌 Definição

* **Uma camada de infraestrutura** (não está no código da aplicação).
* Tem como objetivo **facilitar e gerenciar a comunicação entre serviços**.
* Fica **separado da aplicação** — nenhum código precisa ser alterado.

## 📦 Onde ele atua?

* Totalmente no **campo da infraestrutura**.
* A aplicação continua rodando normalmente, sem mudanças.
* O Service Mesh fica **ao lado da aplicação** (conceito a ser detalhado depois).

---

# 🧩 **Por que usar um Service Mesh?**

## ✔️ Problema que resolve

* Em ambientes com **muitos microserviços**, manter implementações repetidas (ex: autenticação, observabilidade, retries, circuit breaker) em cada serviço gera:

  * Replicação de código;
  * Maior esforço de manutenção;
  * Complexidade para atualizações;
  * Possíveis inconsistências entre serviços.

## ✔️ Solução

* Service Mesh abstrai essas funcionalidades para a **camada de infraestrutura**, deixando o ecossistema:

  * Mais **agnóstico** ao código da aplicação;
  * Mais **independente**;
  * Com **menos duplicação** de código.

---

# 👥 **Impacto no time de desenvolvimento**

* A aplicação **não precisa implementar lógica adicional** (ex: lógica de comunicação).
* Desenvolvedores podem **nem saber** que o Service Mesh está ali.
* A manutenção normalmente fica com o time de **SRE ou DevOps**.

---

# 🧱 **Como o Service Mesh funciona (visão inicial)**

* Ele roda **ao lado da aplicação**, geralmente via *sidecars* (conceito aprofundado depois).
* É responsável por:

  * Controlar o tráfego entre serviços;
  * Implementar políticas de comunicação;
  * Prover observabilidade;
  * Aplicar segurança (ex: mTLS);
  * Executar balanceamento inteligente.

---

# 🏗️ **Quando usar Service Mesh?**

## Ideal para:

* **Arquiteturas de microserviços**;
* Cenários com **muitos serviços** rodando;
* Ambientes gerenciados por **Kubernetes** (o uso mais comum);
* Ecossistemas que exigem:

  * Observabilidade avançada;
  * Segurança de tráfego entre serviços;
  * Controle de políticas;
  * Resiliência de comunicação.

## Não recomendado para:

* **Aplicações monolíticas** — seria *overengineering*.

---

# 🛠️ **Onde pode ser usado**

* Principalmente em **clusters Kubernetes**.
* Também pode rodar em:

  * Nomad;
  * ECS;
  * Máquinas virtuais (menos comum).

---

# 🧭 **O que vem a seguir no curso**

* Detalhar **benefícios e casos de uso** de Service Mesh;
* Expandir os conceitos dentro de Kubernetes;
* Criar um cluster;
* Deployar os componentes do mesh;
* Testar comunicação e observabilidade.
