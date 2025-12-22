
# Banco API – Testes de Performance com GRAFANA K6 🚀

## 📌 Introdução
Este repositório tem como objetivo centralizar e organizar os **testes de performance** da aplicação **Banco API**, utilizando **JavaScript** e a ferramenta **Grafana k6**.

Os testes aqui descritos permitem avaliar métricas essenciais como **tempo de resposta**, **throughput**, **taxa de erro** e **estabilidade da API sob carga**, fornecendo subsídios para análises técnicas e tomada de decisão.

## 🛠️ Tecnologias Utilizadas
- **JavaScript (ES6+)**
- **Grafana k6**
- **k6 Web Dashboard**
- **Git / GitHub**

## 📂 Estrutura do Repositório
```bash
banco-api-Performance/
│
├── tests/
│   ├── login.test.js
│   ├── autenticação.js
│   └── transferencias.test.js
│
├── fixtures/
│   └── usuários e payloads.json
│
├── utils/
│   └── helpers.js
│
├── results/
│   └── reports/
│
├── README.md
└── package.json
```

## 🎯 Objetivo de Cada Grupo de Arquivos

### 📁 tests/
Scripts de testes de performance organizados por funcionalidade ou endpoint.

### 📁 fixtures/
Dados estáticos e massas utilizadas nos testes.

### 📁 utils/
Funções utilitárias reutilizáveis.

### 📁 results/
Armazena relatórios e resultados das execuções.

## ⚙️ Modo de Instalação

### Pré-requisitos
- Node.js (opcional)
- Grafana k6

### Clonar o repositório
```bash
git clone https://github.com/ViniciusFLeal/banco-api-Performance.git
cd banco-api-Performance
```

## ▶️ Modo de Execução

### Execução simples
```bash
k6 run tests/login.test.js
```

### Execução com dashboard em tempo real
```bash
K6_WEB_DASHBOARD=true k6 run tests/login.test.js
```

### Exportação de relatório
```bash
k6 run --out json=results/reports/login-report.json tests/login.test.js
```

## 📈 Considerações Finais
Repositório estruturado para padronizar e facilitar testes de performance com k6.
