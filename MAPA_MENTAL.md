# 🗺️ MAPA MENTAL - SERVICE MESH

---

## 🎯 VISÃO GERAL

```
                           SERVICE MESH
                                 |
                    (Camada de Infraestrutura)
                                 |
                    Facilita comunicação entre
                         microserviços
                    Sem alterar código da app
```

---

## 📚 PARTE 1: FUNDAMENTOS

### 1️⃣ **O QUE É SERVICE MESH?**

```
Definição: Camada de infraestrutura para gerenciar comunicação entre serviços

Características:
├─ Separado da aplicação
├─ Sem mudanças no código
├─ Gerencia múltiplos serviços
└─ Atua na infraestrutura
```

**Quando usar:**
- Arquiteturas de microserviços
- Muitos serviços rodando
- Clusters Kubernetes (uso mais comum)
- Ambientes com exigências de observabilidade, segurança, controle

**Quando NÃO usar:**
- Aplicações monolíticas (overengineering)

---

### 2️⃣ **PROBLEMAS QUE RESOLVE**

```
┌─────────────────────────────────────┐
│      PROBLEMAS TRADICIONAIS         │
├─────────────────────────────────────┤
│ ❌ Duplicação de código             │
│ ❌ Difícil manutenção               │
│ ❌ Inconsistências entre serviços   │
│ ❌ Baixa visibilidade               │
│ ❌ Falta de segurança               │
│ ❌ Sem controle de resiliência      │
└─────────────────────────────────────┘
         SOLUÇÃO: SERVICE MESH
┌─────────────────────────────────────┐
│      FUNCIONALIDADES CENTRALIZADAS  │
├─────────────────────────────────────┤
│ ✅ Resiliência (Retry, Timeout)     │
│ ✅ Circuit Breaker                  │
│ ✅ Observabilidade avançada         │
│ ✅ mTLS (criptografia)              │
│ ✅ Estratégias de deploy            │
│ ✅ Balanceamento inteligente        │
│ ✅ Políticas de tráfego             │
└─────────────────────────────────────┘
```

#### **🛡️ RESILIÊNCIA**
- **Retry**: retentativas automáticas
- **Timeout**: controle de tempo limite
- **Fault Injection**: simular falhas
- **Circuit Breaker**: impedir cascata de falhas

#### **🔌 CIRCUIT BREAKER**
```
Estados:
├─ FECHADO → tráfego normal
├─ ABERTO → bloqueia chamadas
└─ HALF-OPEN → teste de recuperação

Benefício: Evita "blast radius" (cascata de falhas)
```

#### **📡 OBSERVABILIDADE**
- Métricas prontas
- Dashboards automáticos
- Integração: Prometheus, Grafana, Kiali
- Visibilidade de latência, erros, tráfego

#### **🚀 ESTRATÉGIAS DE DEPLOY**
- Canary deployments
- Blue-green deployments
- Gradual rollouts
- Rolling updates

---

### 3️⃣ **CONCEITOS FUNDAMENTAIS**

```
┌──────────────────────────────────────┐
│    CONCEITOS-CHAVE DO SERVICE MESH   │
└──────────────────────────────────────┘
```

#### **🔐 mTLS (Mutual TLS)**
```
Problema:
├─ HTTP sem criptografia entre serviços
├─ Sem validação de quem chamou
└─ Serviços precisam comunicar dentro do cluster

Solução (mTLS):
├─ Criptografia entre serviços
├─ Autenticação via certificados
├─ Garante identidade do cliente
└─ Gerenciado automaticamente pelo mesh
```

#### **🔄 RETRY, TIMEOUT E CONTROLE DE FLUXO**
```
Tradicional (no código):
├─ Retry manual
├─ Timeout no código
├─ Enfileiramento customizado
└─ Duplicado em cada serviço

Com Mesh (no sidecar):
├─ Retry automático
├─ Timeout padronizado
├─ Controle fora da aplicação
└─ Comportamento único em todo eco
```

#### **🚦 CIRCUIT BREAKER**
```
Objetivo: Evitar problema localizado derrubar rede

Processo:
1. Detecta padrões de erro
2. Abre o circuito automaticamente
3. Impede novas chamadas prejudiciais
4. Testa recuperação (half-open)
5. Realiza retries controlados
```

#### **📊 OBSERVABILIDADE PONTA A PONTA**
```
Visibilidade de:
├─ Latência
├─ Falhas
├─ Dependências
├─ Tráfego entre serviços
└─ Fluxo de chamadas
```

---

## 📦 PARTE 2: IMPLEMENTAÇÃO

### 4️⃣ **FERRAMENTAS DE SERVICE MESH**

```
┌──────────────────────────────────────┐
│    PRINCIPAIS FERRAMENTAS            │
└──────────────────────────────────────┘

1. LINKERD (Top 2)
   ├─ CNCF
   ├─ Open source
   ├─ Escrito em Rust
   ├─ Leve e performático
   └─ Simples de operar

2. ISTIO (Top 1 - Mais usado)
   ├─ IBM + Google + Lyft
   ├─ CNCF
   ├─ Open source
   ├─ Baseado em Envoy
   └─ Mais recursos

3. AWS APP MESH
   ├─ Da AWS
   ├─ Pago
   ├─ Integração nativa AWS
   └─ Não open source

4. KUMA (by Kong)
   ├─ Kong API Gateway
   ├─ Open source
   ├─ Gerenciamento visual (Konga)
   └─ Em crescimento

5. CONSUL CONNECT (HashiCorp)
   ├─ Service Discovery
   ├─ Integra com Nomad
   ├─ Menos adotado
   └─ Bom para Nomad

6. CILIUM SERVICE MESH
   ├─ Parte do Cilium
   ├─ Baseado em eBPF
   ├─ Muito performático
   └─ Em crescimento
```

---

### 5️⃣ **SIDECAR (O Proxy)**

```
┌──────────────────────────────────────┐
│    CONCEITO: SIDECAR                 │
└──────────────────────────────────────┘

Definição:
├─ Proxy que roda ao lado da aplicação
├─ Intercepta TODO tráfego de entrada/saída
├─ Vive no mesmo Pod (Kubernetes)
└─ Container separado e isolado

Função Principal:
├─ Atua como PROXY INTELIGENTE
├─ Intercepta requisições
├─ Decide se app pode receber tráfego
├─ Bloqueia requisições problemáticas
└─ Estende funcionalidades sem alterar código

Desacoplamento:
├─ Lógica de infraestrutura NO SIDECAR
├─ Aplicação NÃO conhece o proxy
├─ Implementação da app NÃO é afetada
└─ Evolução independente de ambos
```

#### **🔄 FLUXO DE COMUNICAÇÃO COM SIDECAR**

```
Sem Service Mesh:
    Serviço A → Serviço B

Com Service Mesh:
    Serviço A → Sidecar A → Sidecar B → Serviço B
              (proxy)    (proxy)
              (comunica entre si com padrões)

Benefícios:
├─ Segurança (mTLS)
├─ Observabilidade
├─ Resiliência
├─ Controle de tráfego
└─ Sem mudanças na app
```

#### **📦 ESTRUTURA DE POD COM SIDECAR**

```
POD (Unidade de Deploy no Kubernetes)
│
├─ Container 1: Aplicação
│  └─ Lógica de negócio
│
├─ Container 2: Sidecar (Proxy)
│  ├─ Envoy Proxy (geralmente)
│  ├─ Gerencia tráfego
│  ├─ Implementa políticas
│  └─ Coleta métricas
│
└─ Compartilham: Namespace de rede
   (mas SÃO isolados em exec/filesystem)

Nota: SEM BOA PRÁTICA: múltiplas apps + sidecar no mesmo Pod
      BOA PRÁTICA: sidecar é EXCEÇÃO à regra (pois é infraestrutura)
```

#### **✅ MÚLTIPLOS SIDECARS**

```
Possível ter:
├─ 1 sidecar do Service Mesh (ex: Istio Envoy)
├─ 1 sidecar do Vault (segredos)
├─ 1 sidecar de logging
└─ ... (quantos forem necessários)

No curso: Apenas sidecar do Service Mesh
```

---

### 6️⃣ **SIDECAR NO KUBERNETES**

```
┌────────────────────────────────────────┐
│    ARQUITETURA: POD COM SIDECAR        │
└────────────────────────────────────────┘

Múltiplos Containers num Pod:
├─ Pod CAN rodar N containers
├─ Historicamente: 1 app por Pod (boa prática)
├─ EXCEÇÃO: Sidecar é infraestrutura
└─ Faz sentido mesma unidade lógica

Problema da Declaração Manual:
├─ Colocar sidecar em cada YAML = tedioso
├─ Não escala bem
├─ Risco de esquecer
├─ Difícil manter padrão

Solução: INJEÇÃO AUTOMÁTICA DE SIDECAR

Via Admission Webhook:
├─ Quando Pod é admitido no cluster
├─ Istio verifica namespace
├─ Se injeção habilitada → injeta proxy automaticamente
├─ Pode ser por namespace ou cluster todo
└─ Padronizado e sem erro humano
```

#### **🏗️ INJEÇÃO AUTOMÁTICA**

```
Configuração por Namespace:
├─ Label namespace: istio-injection=enabled
├─ Todo app no namespace recebe sidecar
├─ Automático e escalável
└─ Aplicações novas já nascem integradas

Benefícios:
├─ Padronização
├─ Evita erros humanos
├─ Escalabilidade
├─ Service mesh sempre presente
└─ Gestão centralizada
```

---

### 7️⃣ **GERENCIAMENTO: ISTIO NO KUBERNETES**

```
┌────────────────────────────────────────┐
│    GERENCIAMENTO E OPERAÇÃO            │
└────────────────────────────────────────┘

INSTALAÇÃO DO ISTIO (Dia Zero)

Métodos:
├─ kubectl (básico)
└─ Helm (recomendado)
   ├─ Package manager Kubernetes
   ├─ Empacotar YAMLs
   ├─ Gerenciar versões
   └─ Facilita atualizações

INJEÇÃO AUTOMÁTICA DE SIDECAR

Por que habilitar:
├─ Evita declaração manual em cada Deployment
├─ Escalável
├─ Garante padrão em todas as apps

Como funciona:
├─ Admission webhook
├─ Verifica namespace
├─ Injeta container proxy automaticamente
└─ Sem modificações manuais

DESCOBERTA DE SERVIÇOS

Como o Istio descobre:
├─ Usa API nativa do Kubernetes
├─ Aproveita Match Labels
├─ Aproveita Selectors
└─ Integra com Services do K8s

NAMESPACE DO ISTIO

Componentes vivem em:
├─ istio-system (padrão)
├─ Pode ser outro nome (não comum)
├─ Ali ficam:
│  ├─ Control Plane
│  ├─ Webhooks
│  ├─ Proxy Injector
│  └─ Outros componentes

CLI DO ISTIO: istioctl

Ferramenta oficial para:
├─ Diagnóstico
├─ Instalação local
├─ Inspeção da malha
├─ Gerenciamento de recursos
└─ Uso local principalmente
```

---

### 8️⃣ **ARQUITETURA DO ISTIO (VISÃO TEÓRICA)**

```
┌────────────────────────────────────────┐
│    ARQUITETURA E DESIGN                │
└────────────────────────────────────────┘

ISTIO É UMA CRD (Custom Resource Definition)

Característica:
├─ Estende API do Kubernetes
├─ Manifestos em YAML (próprios do Istio)
├─ Alta integração com Kubernetes
├─ Adiciona novos recursos ao cluster
└─ Sem alterar Kubernetes original

HISTÓRIA

Origem:
├─ Criado por: IBM, Google, Lyft
├─ Lançado em: 2017
├─ Suporte Ambient Mode: 2022
├─ Mantido por: CNCF
└─ CNCF também cuida de: Kuma, Cilium, Linkerd

MODOS DE FUNCIONAMENTO

1. SIDECAR MODE (mais comum)
   ├─ Cada Pod recebe proxy Envoy extra
   ├─ Segundo container no Pod
   ├─ Tradicional e amplamente usado
   └─ Modo do curso

2. AMBIENT MODE (mais novo)
   ├─ Elimina sidecar
   ├─ Sem dois containers por Pod
   ├─ Lógica movida para nó (node)
   ├─ Ainda pouco difundido
   └─ Alternativa futura

ADD-ONS DO ISTIO

Ampliam funcionalidades:
├─ Observabilidade
├─ Dashboards
├─ Métricas
├─ Logs
├─ Tracing
└─ Fluxo: Instalar Istio → Instalar add-ons
```

#### **🧱 ARQUITETURA: CONTROL PLANE + DATA PLANE**

```
┌─────────────────────────────────────────┐
│         ISTIO ARCHITECTURE              │
└─────────────────────────────────────────┘

          ┌──────────────────┐
          │  CONTROL PLANE   │ ← Cerebro
          │                  │
          ├─ Configuração    │
          ├─ Políticas       │
          ├─ Regras tráfego  │
          └─ Segurança       │
                   ↓
          (Comunica com)
                   ↓
          ┌──────────────────┐
          │  DATA PLANE      │ ← Executa
          │                  │
          ├─ Tráfego dados   │
          ├─ Comunicação     │
          ├─ Observabilidade │
          ├─ Segurança       │
          └─ Envoy Proxies   │
                   ↓
          (Implementa politicas
           do Control Plane)

Conceito similar ao Kubernetes:
├─ Kubernetes Control Plane: orquestra containers
└─ Istio Control Plane: orquestra tráfego

INSTALAÇÕES MULTICLUSTER E MULTITENANT

Suportado:
├─ Uma malha em vários clusters
├─ Múltiplas malhas em um cluster
├─ Adequado para empresas grandes
└─ Segmentação por tenant
```

---

### 9️⃣ **ENVOY PROXY (FUNDAMENTO DO ISTIO)**

```
┌────────────────────────────────────────┐
│    ENVOY PROXY                         │
└────────────────────────────────────────┘

O QUE É?

Definição:
├─ Base do Istio
├─ Proxy altíssimo desempenho
├─ Projetado para microsserviços modernos
├─ Desenvolvido originalmente por Lyft
└─ Agora open source + CNCF

CAMADAS OSI EM QUE ATUA

Camada 4 (TCP):
├─ Controle de tráfego em nível protocolo
├─ Operações de rede pura
└─ Roteamento básico

Camada 7 (HTTP/GRPC):
├─ Inspeção e roteamento inteligente
├─ Entende aplicação
├─ Roteamento por headers, paths, etc
└─ Mais poderoso que L4

Resultado:
├─ Alto desempenho
├─ Controle fino de tráfego
├─ Tráfego interno otimizado
└─ Adapto a microsserviços

DESIGN DESACOPLADO

Desde o início:
├─ Totalmente desacoplado da aplicação
├─ App NÃO precisa conhecer Envoy
├─ App NÃO precisa interagir com proxy
├─ Zero dependência de código
└─ Proxy funciona como rede independente

Resultado:
├─ Isolamento total
├─ Flexibilidade
├─ Transparente para desenvolvedores

ABSTRAÇÃO DE REDE

Oferece:
├─ Alta abstração de detalhes de rede
├─ Dev NÃO precisa saber protocolos complexos
├─ Encapsula:
│  ├─ Regras de tráfego
│  ├─ Retries, timeouts, balanceamento
│  ├─ Observabilidade
│  ├─ Telemetria
│  └─ Segurança
└─ Facilita construção de serviços distribuídos

PAPEL NO ISTIO: DATA PLANE

Onde vive:
├─ Exclusivamente no Data Plane
├─ Um Envoy por Pod (como sidecar)

Responsabilidades:
├─ Gerenciar tráfego entre serviços
├─ Aplicar políticas do Control Plane
├─ Coletar métricas e telemetria
├─ Suportar mTLS
├─ Suportar retries
├─ Suportar circuit breaker
└─ Suportar todos os recursos de mesh

RESUMO ENVOY

┌─────────────────────┐
│ Envoy Proxy         │
├─────────────────────┤
│ ✅ L4 (TCP) + L7    │
│ ✅ Alto desempenho  │
│ ✅ Desacoplado      │
│ ✅ Open source      │
│ ✅ Base do Istio    │
│ ✅ Data Plane       │
│ ✅ Transparente     │
└─────────────────────┘
```

---

## 🎓 SÍNTESE FINAL

```
┌──────────────────────────────────────────┐
│   SERVICE MESH = CAMADA DE INFRAESTRUTURA│
└──────────────────────────────────────────┘

Solve:                          Via:
├─ Resiliência    ────────────→ Circuit Breaker, Retry, Timeout
├─ Segurança      ────────────→ mTLS, políticas de rede
├─ Observabilidade ───────────→ Métricas, tracing, dashboards
├─ Controle       ────────────→ Políticas centralizadas
└─ Padronização   ────────────→ Comportamento único em todos

Implementado Por:             Baseado Em:
├─ Linkerd         ────────────→ Rust (leve)
├─ Istio           ────────────→ Envoy Proxy
├─ AWS App Mesh    ────────────→ Proprietary
├─ Kuma            ────────────→ Kong
├─ Cilium SM       ────────────→ eBPF (kernel)
└─ Consul Connect  ────────────→ HashiCorp

Arquitetura:                   Execução:
├─ Control Plane  (políticas) ────────────→ Configura
├─ Data Plane     (tráfego)   ────────────→ Envoy Proxies (sidecars)
└─ Sidecar Injection (automática)         ────────────→ Um por Pod

Ecossistema:
├─ Kubernetes     ────────────→ Orquestração de containers
├─ Service Mesh   ────────────→ Orquestração de tráfego
├─ Observabilidade ──────────→ Prometheus, Grafana, Kiali
└─ Aplicação      ────────────→ Lógica de negócio (inalterada)
```

---

## 📋 CHECKLIST DE APRENDIZADO

```
CONCEITOS FUNDAMENTAIS:
☐ O que é Service Mesh
☐ Problemas que resolve
☐ Por que usar em microserviços

TECNOLOGIA:
☐ O que é Sidecar
☐ Injeção automática
☐ Comunicação Service A → Sidecar → Service B

FERRAMENTAS:
☐ Principais: Istio, Linkerd, etc
☐ Por que Istio é mais usado
☐ Alternativas e seus usos

ARQUITETURA:
☐ Control Plane (cerebro)
☐ Data Plane (execução)
☐ Envoy Proxy como base

KUBERNETES:
☐ Pods com múltiplos containers
☐ Namespace istio-system
☐ Discovery de serviços
☐ Admission webhooks

SECURITY:
☐ mTLS entre serviços
☐ Políticas de rede
☐ Certificados automáticos

FEATURES:
☐ Circuit Breaker
☐ Retry e Timeout
☐ Observabilidade
☐ Canary deployments
```

---

## 🚀 PRÓXIMOS PASSOS

```
1. Praticar (mãos na massa)
   ├─ Criar cluster Kubernetes local
   ├─ Instalar Istio com Helm
   ├─ Criar aplicações de teste
   └─ Injetar sidecars automáticos

2. Aprofundar em Recursos Istio
   ├─ VirtualService
   ├─ DestinationRule
   ├─ Gateway
   ├─ ServiceEntry
   └─ Policies

3. Observabilidade
   ├─ Instalar add-ons
   ├─ Kiali (visualização)
   ├─ Prometheus (métricas)
   ├─ Grafana (dashboards)
   └─ Jaeger (tracing)

4. Production Ready
   ├─ Multicluster setup
   ├─ Policies de segurança
   ├─ Monitoring e alerting
   └─ Performance tuning
```

---

**Criado em:** Dezembro 2025  
**Baseado em:** Anotações 1-9 (Rocketseat DevOps + Service Mesh)  
**Status:** 📖 Guia de referência rápida
