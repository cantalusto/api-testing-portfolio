# 🚀 Portfólio: Automação de Testes de API com Postman e CI/CD

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?style=for-the-badge&logo=json&logoColor=white)

![GitHub Actions Status](https://github.com/[cantalusto]/[api-testing-portfolio]/actions/workflows/api-tests.yml/badge.svg)

##  

Este projeto demonstra habilidades avançadas na criação e automação de testes de API em um pipeline profissional de CI/CD. O objetivo é validar integralmente o funcionamento de endpoints de APIs públicas, garantindo a qualidade através de validações de status codes, performance e estrutura de dados.

## 🎯 Objetivo do Projeto

Implementar uma solução completa de automação de testes de API que demonstra:

- **Cobertura Abrangente:** Testes funcionais e não-funcionais
- **Integração Contínua:** Pipeline automatizado com GitHub Actions
- **Validação de Performance:** Garantia de tempos de resposta adequados
- **Validação de Contrato:** Verificação rigorosa de schemas JSON
- **Relatórios Profissionais:** Geração de reports para análise de qualidade

## ⚡ Tecnologias Utilizadas

* **Postman:** Criação e gestão de coleções de testes
* **Newman:** Execução CLI de coleções Postman
* **Node.js:** Ambiente de execução para automação
* **GitHub Actions:** Pipeline de CI/CD profissional
* **JSONPlaceholder:** API REST pública para demonstração
* **JUnit Reporter:** Geração de relatóros padronizados

## 🧪 Suíte de Testes Implementada

A suíte de testes em `/postman` executa validações avançadas nos endpoints da API **JSONPlaceholder**:

### 🔍 **Testes no Endpoint `GET /posts/1`**
- ✅ **Status Code Validation:** Verificação rigorosa de `200 OK`
- ⚡ **Performance Check:** Resposta em menos de **500ms**
- 📋 **Schema Validation:** Validação completa da estrutura JSON
- 🔒 **Data Type Checking:** Verificação de tipos de dados corretos

### 🛠️ **Testes no Endpoint `POST /posts`**
- ✅ **Status Code Validation:** Confirmação de `201 Created`
- ⚡ **Performance Assurance:** Resposta em menos de **800ms**
- 🔄 **Data Integrity:** Validação de idempotência dos dados
- 📊 **Response Matching:** Confirmação dos dados enviados vs recebidos

## 🚀 Como Executar os Testes

### ⚡ **Execução Local Rápida**

1. **Clone o Repositório:**
```bash
git clone https://github.com/[cantaluso]/api-automation-portfolio.git
cd api-automation-portfolio
```

2. **Instalação de Dependências:**
```bash
npm install
```

3. **Execução dos Testes:**
```bash
npm run test:api
```

### 🔄 **Automação CI/CD**

O pipeline profissional está configurado no GitHub Actions e é acionado automaticamente:

**Gatilhos de Execução:**
- 🎯 **Push** para a branch `main`
- 🔄 **Pull Requests** direcionados à `main`
- ⏰ **Agendamentos** programados (opcional)

**Monitoramento:**
Acompanhe todas as execuções na aba **"Actions"** do repositório com logs detalhados e status em tempo real.

## 📊 Relatórios e Métricas

### 📈 **Relatório JUnit XML**
- Localização: `/reports/junit-report.xml`
- Integração com ferramentas de qualidade
- Histórico de execuções completo

### 📋 **Métricas Coletadas**
- ✅ Taxa de sucesso dos testes
- ⏱️ Tempo de resposta por endpoint
- 📊 Estatísticas de performance
- 🔍 Detalhamento de falhas

## 🏗️ Estrutura do Projeto

```
api-automation-portfolio/
├── .github/workflows/
│   └── api-tests.yml          # Pipeline CI/CD
├── postman/
│   ├── collection.json        # Coleção de testes
│   └── environment.json       # Variáveis de ambiente
├── reports/
│   └── junit-report.xml       # Relatórios gerados
├── package.json               # Dependências e scripts
└── README.md                  # Documentação
```

## 👨‍💻 Autor

**Desenvolvido por [Lucas Cantarelli Lustosa]**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-cantarelli-lustosa-aab5492ba/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/cantalusto)

---

Feito com ❤️ e melhores práticas de automação de testes.