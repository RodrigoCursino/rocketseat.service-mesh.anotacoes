Aqui estão **anotações completas, claras e organizadas** para consulta futura, baseadas na descrição do vídeo sobre **quais problemas o Service Mesh resolve**.

---

# 🧠 **Anotações – Problemas que o Service Mesh Resolve**

## 🎯 Visão geral

O Service Mesh resolve problemas relacionados à **comunicação entre serviços**, principalmente em arquiteturas de **microserviços**.
Ele ajuda a garantir **resiliência**, **segurança**, **observabilidade**, **controle de tráfego** e **padronização**, sem exigir mudanças no código da aplicação.

---

# 🛡️ 1. **Resiliência**

O Service Mesh pode gerenciar automaticamente mecanismos de resiliência que, tradicionalmente, seriam implementados no código.

### 🔧 Funcionalidades que podem ir para o Mesh:

* **Fault Injection** – simular falhas para testar comportamento.
* **Retry** – retentativas automáticas.
* **Timeout** – controle de tempo limite nas requisições.
* **Circuit Breaker** – impedir chamadas para serviços com falhas repetidas.

### ❗ Por que isso é importante?

* Em aplicações com **muitos microserviços**, colocar tudo isso no código gera:

  * Duplicação;
  * Complexidade;
  * Aumento do esforço para manter;
  * Risco de configurações divergentes;
  * Alterações manuais (ex: env vars para desativar fluxos).

### ✔️ Benefício usando Service Mesh

* Toda a lógica fica centralizada na **infraestrutura**.
* A aplicação **não precisa saber** de nada disso.
* É possível controlar e definir políticas globalmente.

---

# 🔌 2. **Circuit Breaker (explicado no vídeo)**

### O que é?

Mecanismo para impedir que um serviço **B** continue chamando um serviço **C** que está com problemas.

### Estados:

* **Fechado** → tráfego fluindo normalmente.
* **Aberto** → chamadas são interrompidas; falhas contínuas foram detectadas.
* **Half-open** → fase de teste para verificar se o serviço voltou.

### Exemplo:

* Serviço **C** falha e gera vários erros `5xx`.
* O Mesh abre o circuito automaticamente se atingir, por exemplo:

  * *5 erros 5xx em sequência*.
* Serviço **B** para de chamar **C**, evitando aumentar o problema.
* Depois ocorre retentativa automática.

### Benefício:

Evita ampliar um problema local e gerar um "**blast radius**" (efeito cascata) na rede.

---

# 📡 3. **Observabilidade Avançada**

O Service Mesh melhora muito a visibilidade do tráfego entre serviços.

### Possibilidades:

* Métricas prontas de comunicação.
* Dashboards automáticos.
* Integração com:

  * **Prometheus**
  * **Grafana**
  * **Kiali** (citato como IEG no vídeo)
* Visualização da “malha” e fluxos entre serviços.

### Benefício

* Entendimento claro de:

  * Latência,
  * Erros,
  * Volume de tráfego,
  * Fluxo de chamadas.

---

# 🚀 4. **Estratégias de Deploy**

O Mesh auxilia em estratégias além do *rolling update* comum no Kubernetes.

### Exemplos:

* **Blue-Green Deployment**

  * A nova versão só recebe tráfego quando validada.
* **A/B Testing**

  * Usuários recebem versões diferentes simultaneamente.
* **Canary Deployment**

  * Uma porcentagem (ex.: 10%, 20%, 50%) recebe a nova versão gradualmente.

### Observação do vídeo:

* Outras ferramentas especializadas existem, mas o Mesh também suporta.
* Ótimo para testes e rollouts controlados.

---

# 🧼 5. **Evitar duplicação de código**

Sem o Mesh:

* Cada serviço precisa implementar:

  * retry,
  * timeout,
  * logs,
  * autenticação,
  * circuit breaker,
  * segurança,
  * observabilidade.

Com o Mesh:

* Tudo centralizado.
* Maior **manutenibilidade**.
* Código da aplicação fica **limpo e agnóstico**.

---

# 🔐 6. **Segurança – mTLS**

O Service Mesh permite habilitar **mTLS (Mutual TLS)** entre serviços dentro do cluster.

### Por que é útil?

* Garante:

  * Autenticação do serviço que está chamando,
  * Comunicação criptografada,
  * Confiança entre serviços.

### Importante:

* Usar Mesh **só para mTLS** é **over-engineering**.
* mTLS é apenas **mais um benefício**, não o único motivo para usar Mesh.

---

# 🛣️ 7. **Gerenciamento de tráfego**

O Mesh ainda permite:

* Roteamento inteligente,
* Balanceamento de carga,
* Redirecionamento condicional,
* Controle de fluxos complexos.

Tudo isso sem mudar uma linha no código da aplicação.

---

# 📌 **Resumo final – O que o Service Mesh resolve**

* Resiliência automática
* Circuit breaker gerenciado pela infraestrutura
* Observabilidade completa da malha
* Deploys avançados (A/B, blue-green, canary)
* Redução de duplicação de código
* Segurança via mTLS
* Gerenciamento e controle de tráfego

Ele centraliza regras críticas na infraestrutura, mantendo os serviços simples.
