# Análise e Controle de Risco de Produto

## Tabela FMEA

| Função do Produto | Modo de Falha | Efeito da Falha | Causa | S | O | D | RPN | Ação |
|------------------|--------------|-----------------|--------|---|---|---|-----|------|
| Login | Falha no login | Usuário não acessa o app | Erro na validação | 9 | 4 | 3 | 108 | Teste de autenticação |
| Cadastro familiar | Familiar não cadastrado | Falha no monitoramento | Erro no salvamento | 8 | 5 | 4 | 160 | Teste de persistência |
| Localização | Localização incorreta | Risco à segurança | GPS falha | 10 | 3 | 5 | 150 | Teste de geolocalização |
| Alertas | Notificação não enviada | Usuário não recebe aviso | Erro no sistema | 9 | 4 | 5 | 180 | Teste de notificações |
| Histórico de saúde | Dados não registrados | Perda de informação | Falha no banco | 8 | 4 | 4 | 128 | Teste de armazenamento |

## Matriz FMEA

- Alta Severidade + Alta Ocorrência = Risco Crítico  
- Alta Severidade + Baixa Ocorrência = Monitorar  
- Baixa Severidade + Alta Ocorrência = Melhorar  
- Baixa Severidade + Baixa Ocorrência = Aceitável  