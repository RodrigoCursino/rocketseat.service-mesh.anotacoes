Aqui estão **anotações completas, claras e organizadas**, baseadas na transcrição do vídeo — prontas para consulta futura no módulo de **Service Mesh**:

---

# 🧠 **Anotações – Ferramentas de Service Mesh**

## 🎯 Introdução

Agora que já entendemos o conceito de **Service Mesh**, o vídeo apresenta as principais ferramentas que implementam essa tecnologia.
A maior parte funciona de maneira semelhante, compartilhando os mesmos conceitos essenciais (sidecar, controle de tráfego, segurança, observabilidade).

---

# 🥇 **1. Linkerd**

### 📌 Características:

* Uma das ferramentas **mais famosas** de Service Mesh.
* Sempre aparece em buscas como "Service Mesh".
* Mantida pela **CNCF**.
* **Totalmente open source**.
* Escrito em **Rust** → extremamente **leve** e performático.
* É considerado o **top 2** em adoção no mercado.

### ✔️ Pontos fortes:

* Baixo consumo de recursos.
* Simples de operar.
* Focado no essencial.

---

# 🟧 **2. AWS App Mesh**

### 📌 Características:

* Ferramenta **da AWS** (não open source).
* Possui custo de utilização.
* Implementação **muito similar** às outras ferramentas de mesh.

### ✔️ Diferenças importantes:

* Você paga:

  * **a ferramenta** (por não ser open source);
  * **o gerenciamento**, pois é provido pela AWS.
* Para quem já usa AWS, integração é facilitada.

---

# 🐻 **3. Kuma (by Kong)**

### 📌 Características:

* Criado pela empresa do **Kong API Gateway**.
* Faz parte do ecossistema do Kong.
* Possui interface de gerenciamento (Konga).
* Também é uma ferramenta **open source**.

### ✔️ Pontos fortes:

* Integração natural com soluções da Kong.
* Crescendo em adoção.
* Interessante para quem já utiliza Kong como API Gateway.

---

# 🧭 **4. Consul Connect (HashiCorp)**

### 📌 Características:

* Extensão de Service Mesh dentro do **Consul**, famoso por Service Discovery.
* Criado pela **HashiCorp** (mesma do Terraform e Nomad).
* Integra muito bem com o orquestrador **Nomad**.

### ✔️ Observações:

* Menos utilizado no mercado em comparação a Istio/Linkerd.
* Mais presente em ambientes que utilizam Nomad.

---

# 🐝 **5. Cilium Service Mesh**

### 📌 Características:

* Parte do ecossistema **Cilium**, que provê CNI para Kubernetes.
* Trabalha com **eBPF**, utilizando recursos do kernel Linux.
* **Muito performático** e em crescimento.

### ✔️ Pontos fortes:

* Excelente desempenho por ser baseado em eBPF.
* Integra perfeitamente com quem já usa o Cilium como camada de rede do Kubernetes.

### ✔️ Observação:

* Ainda não é tão utilizado quanto Istio e Linkerd, mas vale estudar.

---

# 🧩 **6. Istio**

### 📌 Características:

* Uma das ferramentas **mais completas** de Service Mesh.
* Extremamente utilizada no mercado.
* Traz uma gama enorme de recursos e capacidades.

### ✔️ Vantagens:

* Abrange praticamente **todos os conceitos** de Service Mesh.
* Muito poderoso e flexível.
* Ótimo para aprendizado, pois contém mais funcionalidades.

### ❗ Desvantagens:

* É **mais pesado**.
* Mais complexo de configurar e gerenciar.
* Consome mais recursos que ferramentas mais simples como Linkerd.

### 🏆 Por que o curso usa Istio?

* É amplamente adotado no mercado.
* Permite explorar mais conceitos.
* É mais completo para fins educacionais.

---

# 📝 **Resumo das recomendações do instrutor**

### Para estudar:

* **Istio** (principal foco do mercado e do curso).
* **Linkerd** (leve, simples, muito bom).
* **Cilium** (tendência forte por causa do eBPF).

### Para complementar:

* Kuma
* Consul Connect
* App Mesh (AWS)

---

# 🧱 **O que vem a seguir**

Antes de entrar no Istio em si, é necessário entender o conceito de **Sidecar**, que é a base de como o Service Mesh roda “ao lado” da aplicação.

Próxima aula → **O que é um Sidecar?**