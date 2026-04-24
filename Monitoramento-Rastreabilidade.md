# Monitoramento: Rastreabilidade

## Requisitos
- R1: Login no aplicativo
- R2: Cadastro de familiares
- R3: Monitoramento de localização
- R4: Envio de alertas
- R5: Registro de dados de saúde

## Modos de Falha
- F1: Falha no login
- F2: Familiar não cadastrado
- F3: Localização incorreta
- F4: Notificação não enviada
- F5: Dados não registrados

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|------|----|----|----|----|----|----|----|----|----|----|
| T1 | A | - | - | - | - | A | - | - | - | - |
| T2 | - | A | - | - | - | - | A | - | - | - |
| T3 | - | - | C | - | - | - | - | C | - | - |
| T4 | - | - | - | A | - | - | - | - | A | - |
| T5 | - | - | - | - | I | - | - | - | - | I |
| TF1 | - | - | - | - | - | P | - | - | - | - |
| TF2 | - | - | - | - | - | - | P | - | - | - |
| TF3 | - | - | - | - | - | - | - | P | - | - |
| TF4 | - | - | - | - | - | - | - | - | P | - |
| TF5 | - | - | - | - | - | - | - | - | - | P |

## Legenda

- P: Pendente  
- C: Em construção  
- I: Implementado  
- A: Aprovado  
- R: Reprovado  
- -: Não se aplica  