Aqui estão **anotações organizadas e claras** com base na descrição do vídeo sobre **Sidecar em Service Mesh**, prontas para consulta futura:

---

# 📘 Anotações – Conceito de Sidecar no Service Mesh

## 🎯 O que é um Sidecar?

* **Sidecar é um proxy que roda ao lado da aplicação**, no mesmo Pod.
* Ele intercepta **todo o tráfego de entrada e saída** da aplicação.
* Foi citado no conceito de Service Mesh (proxy ao lado do serviço), mas aqui é detalhado.

---

## 🧩 Função principal do Sidecar

### ✔ Atua como um **proxy inteligente**

* Intercepta requisições de entrada e saída.
* Decide se a aplicação está saudável para receber tráfego.
* Pode **bloquear requisições problemáticas** antes de chegarem na aplicação.
* Permite estender funcionalidades sem alterar o código da aplicação.

### ✔ Desacopla responsabilidades

* Lógica de infraestrutura (segurança, retries, circuit breaker, observabilidade…) **não fica no código da aplicação**, mas no sidecar.
* A aplicação **não precisa conhecer o proxy**.

---

## 🔄 Comunicação entre serviços

* A comunicação **não é mais serviço A → serviço B**.
* O fluxo passa a ser:
  **Serviço A → Sidecar A → Sidecar B → Serviço B**
* Proxies conversam entre si, mantendo padronização, segurança e controle.

---

## 📦 Sidecar nos Pods

* Cada Pod terá **um container da aplicação** e **um container sidecar**.
* Se houver:

  * 10 Pods → **10 sidecars**
* Sidecar é implantado **por instância**, não por serviço.

---

## 🧱 Arquitetura e Isolamento

* A aplicação e o sidecar rodam em **containers separados dentro do mesmo Pod**.
* São **100% isolados**:

  * A aplicação não conhece o sidecar.
  * O sidecar conhece a aplicação apenas pelo tráfego.
* A implementação da aplicação NÃO é afetada pelo sidecar.
* Permite evolução de infraestrutura sem tocar no código.

---

## 🛡 Benefícios

* Observabilidade centralizada.
* Segurança (mTLS, bloqueio de tráfego, políticas de rede).
* Resiliência (retries, timeout, circuit breaking).
* Padronização entre serviços.
* Descarrega lógica de infra da aplicação para o Mesh.

---

## 🏗 Próximo passo no curso

* Entender como isso se estrutura dentro do **Kubernetes**.
* Ver como um Pod passa a conter **mais de um container** com a chegada do sidecar.
