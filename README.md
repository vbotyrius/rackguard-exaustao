# RackGuard: Sistema de Exaustão de Emergência

Dashboard web que simula, de forma dinâmica, o controle de exaustão de um rack de servidores crítico. Exercício da disciplina de lógica do curso de Análise e Desenvolvimento de Sistemas (Senac Santo Amaro).

🔗 **[Ver demonstração online](https://vbotyrius.github.io/rackguard-exaustao/)**

## O problema
O sistema monitora três entradas:
- **A:** sensor de fumaça (1 = fumaça detectada)
- **B:** sensor de temperatura (1 = superaquecimento)
- **C:** chave de manutenção (1 = técnico em manutenção)

A saída **S** aciona a exaustão e o alarme.

## Regras de negócio
1. Fumaça detectada (A = 1) aciona a exaustão imediatamente, independentemente das outras entradas.
2. Temperatura crítica (B = 1) aciona a exaustão, exceto se o rack estiver em manutenção (C = 1), caso em que o alarme térmico é inibido para evitar falsos disparos.

## Tabela verdade

| A | B | C | S |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

## Expressão booleana
**S = A + (B · C')**

Implementada com portas AND, OR e NOT.

## Funcionalidades do dashboard
- Três chaves interativas para as entradas A (fumaça), B (temperatura) e C (manutenção)
- Painel de status que mostra se a ventilação de emergência e o alarme estão ligados
- Diagnóstico em tempo real: entradas, expressão booleana e saída S
- Botão **Simular fumaça** e botão **Resetar**
- Tabela-verdade exibida na própria página

## Tecnologias
- HTML (dashboard interativo)
- Logic.ly (montagem do circuito lógico)
- GitHub Pages (publicação)

## Como usar
Acesse a [demonstração online](https://vbotyrius.github.io/rackguard-exaustao/) e marque as chaves A, B e C para ver o estado da exaustão mudar conforme a regra de negócio.
