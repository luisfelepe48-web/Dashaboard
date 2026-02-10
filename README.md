# Dashaboard
Dashboard em Excel estruturado para organização, processamento e análise de dados relacionados a planos e produtos. O arquivo separa bases, ativos e cálculos, permitindo análises claras, rastreáveis e fáceis de manter, servindo como apoio à tomada de decisão.
🎯 Objetivo do Dashboard

O dashboard tem como objetivo:
- Centralizar dados brutos (bases)
- Estruturar ativos e parâmetros
- Executar cálculos intermediários
- Consolidar informações relacionadas a planos e produtos
- Apresentar uma visão organizada para análise

O modelo foi construído de forma modular, separando **dados, cálculos e visualização**, facilitando manutenção, auditoria e expansão futura.

---

## 🧩 Estrutura do Arquivo

O arquivo `DASHBOARD.xlsx` é composto pelas seguintes abas:

### 1. **Assets**
Aba destinada à organização de **ativos e parâmetros de apoio** utilizados ao longo do dashboard.

Função principal:
- Servir como base auxiliar para cálculos e referências
- Centralizar informações reutilizáveis

---

### 2. **Bases**
Contém as **bases de dados primárias** do projeto.

Função principal:
- Armazenar dados brutos
- Evitar manipulação direta nas áreas de cálculo e visualização
- Garantir integridade das informações de entrada

---

### 3. **Cálculos**
Aba responsável por todo o **processamento lógico e matemático** do dashboard.

Função principal:
- Executar cálculos intermediários
- Aplicar regras de negócio
- Preparar dados para consolidação e análise

> Esta aba é o núcleo funcional do dashboard.

---

### 4. **XBOX GAME PASS**
Aba dedicada à **análise específica relacionada ao produto/serviço XBOX GAME PASS**.

Função principal:
- Organização de dados específicos do produto
- Apoio à análise comparativa ou individual
- Base para visualizações e conclusões relacionadas a este item

---

### 5. **PLANOS**
Aba focada na **estruturação e análise dos planos disponíveis**.

Função principal:
- Consolidar informações de planos
- Comparar características, valores ou métricas
- Servir como base analítica para decisões estratégicas

---

## ⚙️ Funcionamento Geral

O fluxo lógico do dashboard segue o seguinte padrão:

1. **Entrada de dados** → Aba `Bases`
2. **Referências auxiliares** → Aba `Assets`
3. **Processamento e regras** → Aba `Cálculos`
4. **Análises específicas** → Abas `XBOX GAME PASS` e `PLANOS`
5. **Interpretação dos resultados** → A partir das abas analíticas

Esse modelo reduz erros, melhora a clareza e facilita validações.

---

## 🛠️ Requisitos para Uso

- Microsoft Excel (recomendado Excel 2019 ou superior)
- Habilitação de:
  - Fórmulas
  - Segmentações (slicers), se aplicável
- Não requer macros ou código VBA

---

## 📌 Boas Práticas de Uso

- Não alterar fórmulas na aba **Cálculos** sem validação prévia
- Inserir ou atualizar dados apenas na aba **Bases**
- Manter consistência nos dados para evitar impactos nos resultados
- Fazer cópias antes de alterações estruturais

---

## 📈 Possíveis Evoluções

- Inclusão de novos planos ou produtos
- Expansão das bases de dados
- Integração com Power BI ou outras ferramentas
- Automação de atualização de dados

---

## 👤 Autor

**Luis**

Este projeto tem caráter **analítico e estrutural**, podendo ser utilizado como base para estudos, simulações ou apoio à decisão.
