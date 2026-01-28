# 📊 PLANILHA ICE SCORE - TEMPLATE DETALHADO

## Case Prático - Vertical de Comunidades Slack | Etapa 4

---

## 📋 INSTRUÇÕES DE USO

1. **Copiar para Google Sheets ou Excel**
   - Abra o arquivo `ICE_Score_Planilha_Template.csv`
   - Importe no Google Sheets ou Excel
   - Ou copie a tabela abaixo diretamente

2. **Preencher os dados**
   - Ajuste Impacto, Confiança e Esforço conforme necessário
   - O ICE Score será calculado automaticamente

3. **Fórmula do ICE Score**
   ```
   ICE = (Impacto × Confiança) / Esforço
   ```

---

## 📊 PLANILHA COMPLETA

| # | Feature | Impacto | Confiança (%) | Esforço | ICE Score | Prioridade | Incluir (10u) | Incluir (12u) |
|---|---------|---------|---------------|---------|-----------|------------|---------------|---------------|
| 1 | **Community Starter Plan** | 9 | 85 | 2 | **38.25** | 🥇 1º | ✅ Sim | ✅ Sim |
| 2 | **Onboarding Kit - Templates** | 8 | 90 | 2 | **36.00** | 🥈 2º | ✅ Sim | ✅ Sim |
| 3 | **Onboarding Kit - Setup Wizard** | 9 | 80 | 3 | **24.00** | 🥉 3º | ❌ Não | ✅ Sim |
| 4 | **Health Dashboard - Métricas Básicas** | 7 | 85 | 3 | **19.83** | 4º | ❌ Não | ✅ Sim |
| 5 | **Moderation - Auto-moderation** | 6 | 75 | 2 | **22.50** | 5º | ✅ Sim | ❌ Não |
| 6 | **Onboarding Kit - Welcome Bot** | 6 | 90 | 2 | **27.00** | 6º | ✅ Sim | ✅ Sim |
| 7 | **Health Dashboard - Visualizações** | 6 | 80 | 3 | **16.00** | 7º | ❌ Não | ❌ Não |
| 8 | **Moderation - Role System** | 7 | 70 | 3 | **16.33** | 8º | ❌ Não | ❌ Não |
| 9 | **Health Dashboard - Alertas** | 5 | 75 | 2 | **18.75** | 9º | ❌ Não | ❌ Não |
| 10 | **Moderation - Moderator Tools** | 5 | 80 | 2 | **20.00** | 10º | ❌ Não | ❌ Não |
| 11 | **Onboarding Kit - Playbook** | 4 | 95 | 1 | **38.00** | 11º | ✅ Sim | ❌ Não |
| 12 | **Health Dashboard - Recomendações** | 4 | 60 | 3 | **8.00** | 12º | ❌ Não | ❌ Não |
| 13 | **Moderation - Queue Aprovação** | 4 | 70 | 2 | **14.00** | 13º | ❌ Não | ❌ Não |

---

## 📈 RESUMO POR CENÁRIO

### Cenário 1: 10 Unidades de Esforço

| Feature | Esforço | ICE Score |
|---------|---------|-----------|
| Community Starter Plan | 2 | 38.25 |
| Onboarding Kit - Templates | 2 | 36.00 |
| Onboarding Kit - Welcome Bot | 2 | 27.00 |
| Moderation - Auto-moderation | 2 | 22.50 |
| Onboarding Kit - Playbook | 1 | 38.00 |
| **TOTAL** | **9** | - |

**Features incluídas**: 5  
**Esforço total**: 9 unidades (1 unidade de buffer)

---

### Cenário 2: 12 Unidades de Esforço

| Feature | Esforço | ICE Score |
|---------|---------|-----------|
| Community Starter Plan | 2 | 38.25 |
| Onboarding Kit - Templates | 2 | 36.00 |
| Onboarding Kit - Setup Wizard | 3 | 24.00 |
| Onboarding Kit - Welcome Bot | 2 | 27.00 |
| Health Dashboard - Métricas Básicas | 3 | 19.83 |
| **TOTAL** | **12** | - |

**Features incluídas**: 5  
**Esforço total**: 12 unidades (exato)

---

## 🔢 ESCALAS UTILIZADAS

### Impacto
- **1-3**: Baixo impacto
- **4-6**: Impacto médio
- **7-8**: Alto impacto
- **9-10**: Impacto muito alto

### Confiança
- **50-60%**: Baixa confiança
- **70-80%**: Confiança média
- **85-90%**: Alta confiança
- **95-100%**: Muito alta confiança

### Esforço
- **1**: Esforço muito baixo (1 semana)
- **2**: Esforço baixo (2 semanas)
- **3**: Esforço médio (3 semanas)
- **4-5**: Esforço alto (4-5 semanas)
- **6+**: Esforço muito alto (6+ semanas)

---

## 📊 GRÁFICO DE PRIORIZAÇÃO

### Top 5 Features por ICE Score:

```
1. Community Starter Plan      ████████████████████████████████████ 38.25
2. Onboarding Kit - Templates  ████████████████████████████████ 36.00
3. Onboarding Kit - Playbook   ████████████████████████████████ 38.00
4. Welcome Bot                 ████████████████████████ 27.00
5. Setup Wizard                ████████████████████ 24.00
```

---

## 💡 COMO USAR ESTA PLANILHA

### Para Priorizar Novas Features:

1. **Adicione a nova feature** na tabela
2. **Estime Impacto** (1-10): Quanto impacto terá no outcome?
3. **Estime Confiança** (50-100%): Quão confiantes estamos nesta estimativa?
4. **Estime Esforço** (1-10): Quantas unidades de esforço?
5. **Calcule ICE**: `ICE = (Impacto × Confiança) / Esforço`
6. **Ordene por ICE Score** (maior = maior prioridade)

### Para Ajustar Prioridades:

- Se esforço mudar, recalcule ICE
- Se aprendemos algo novo, ajuste Confiança
- Se outcome mudou, ajuste Impacto
- Reordene a tabela sempre que houver mudanças

---

## 📝 NOTAS IMPORTANTES

1. **ICE Score é uma ferramenta, não a verdade absoluta**
   - Use como guia, mas considere contexto
   - Features com ICE similar podem ter prioridades diferentes por outros motivos

2. **Confiança importa**
   - Features com baixa confiança podem ter estimativas erradas
   - Considere fazer "spikes" (pesquisa) antes de estimar

3. **Dependências importam**
   - Features dependentes podem precisar ser priorizadas juntas
   - Consulte o documento de dependências

4. **Quick Wins são valiosos**
   - Features com esforço baixo e impacto médio podem ser priorizadas
   - Exemplo: Playbook (esforço 1, ICE 38.00)

---

## 🔄 VERSÕES DA PLANILHA

- **v1.0**: Versão inicial com 13 features
- Atualizações futuras serão documentadas aqui

---
