# 📦 Testes de API — Order and Go

Testes de **API REST** com **Postman** para um serviço de pedidos: adição de produtos a kits e cálculo de entrega.

## 🎯 Objetivo
Validar se os endpoints respondem corretamente a dados válidos, inválidos e de limite, verificando **códigos de status** e **corpo da resposta**.

## 🔗 Endpoints testados
| Método | Endpoint | Funcionalidade |
|---|---|---|
| POST | `/api/v1/kits/:id/products` | Adicionar produtos a um kit |
| POST | `/api/v1/orders/delivery` | Calcular custo e possibilidade de entrega |

## 🧪 O que foi feito
- **34 casos de teste** com etapas, corpo da requisição (JSON), resultado esperado e resultado real
- **Análise de valor limite (BVA):** 29, 30 e 31 produtos no kit (limite máximo = 30); faixas de itens e peso; limites de horário de entrega
- **Testes negativos:** kit inexistente, lista vazia, campo ausente, quantidade 0, valores negativos, texto em campo numérico, campos nulos, valores fracionados e extremamente grandes, body vazio

## 📊 Resultados
| Métrica | Valor |
|---|---|
| Casos de teste | **34** |
| ✅ Aprovados | 12 |
| ❌ Reprovados (defeitos encontrados) | **22** |

### 🐞 Principais defeitos encontrados
- Lista de produtos vazia ou ausente retorna **500 Internal Server Error** em vez de 400 Bad Request
- Produto com **ID inexistente** ou **quantidade 0** é adicionado ao kit (200 OK) em vez de ser rejeitado
- No cálculo de entrega, requisições **sem campos obrigatórios**, com **valores negativos**, **texto** ou **nulos** são aceitas com **200 OK** em vez de 400 Bad Request
- Regras de **limite de itens, peso e horário** de entrega não são respeitadas

## 🛠️ Ferramentas
Postman · JSON · HTTP · Google Sheets

## 📚 O que aprendi
- Montar requisições no Postman (método, endpoint, path params, body JSON)
- Validar status code e corpo da resposta
- Aplicar análise de valor limite e testes negativos em APIs
- Perceber como a falta de validação no back-end gera defeitos graves

## 🚀 Melhorias possíveis
- Exportar e versionar a **coleção do Postman** neste repositório
- Automatizar as validações com scripts de teste do Postman (`pm.test`)
- Registrar os defeitos no Jira com prioridade e evidências

## 📂 Arquivos
| Arquivo | Descrição |
|---|---|
| [casos-de-teste-api.csv](./casos-de-teste/casos-de-teste-api.csv) | Casos de teste (visualização direto no GitHub) |
| [planilha-casos-de-teste.pdf](./casos-de-teste/planilha-casos-de-teste.pdf) | Planilha em PDF |
| [planilha-casos-de-teste.xlsx](./casos-de-teste/planilha-casos-de-teste.xlsx) | Planilha original (Excel) |

## 👩‍💻 Autora

**Fernanda Gomes da Silva** — Analista de QA Júnior · Alba Adriatica, Itália
[LinkedIn](https://www.linkedin.com/in/fernanda-gomes-a1aa92296) · [GitHub](https://github.com/paulistaitalia28-cpu) · [Portfólio completo](https://github.com/paulistaitalia28-cpu/QA-Portfolio)

> Projeto desenvolvido no **Bootcamp de Analista de QA da TripleTen** (330h, 2026).
