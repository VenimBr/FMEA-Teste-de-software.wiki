# Análise e Controle de Risco de Produto

## Tabela FMEA

| Função do Produto | Modo de Falha | Efeito da Falha | Causa | S | O | D | RPN | Ação |
|------------------|--------------|-----------------|--------|---|---|---|-----|------|
| Login | Falha no login | Usuário não acessa | Erro validação | 9 | 4 | 3 | 108 | Teste de autenticação |
| Cadastro | Dados não salvos | Perda de dados | Falha no banco | 8 | 5 | 4 | 160 | Teste de persistência |
| Recuperação senha | Email não enviado | Sem acesso | Falha email | 7 | 4 | 5 | 140 | Teste de envio |
| Carrinho | Item não adicionado | Perda de venda | Bug lógica | 9 | 3 | 4 | 108 | Teste funcional |
| Pagamento | Falha no pagamento | Compra não concluída | API erro | 10 | 3 | 5 | 150 | Teste integração |

## Matriz FMEA

- Alta Severidade + Alta Ocorrência = Risco Crítico
- Alta Severidade + Baixa Ocorrência = Monitorar
- Baixa Severidade + Alta Ocorrência = Melhorar
- Baixa Severidade + Baixa Ocorrência = Aceitável
