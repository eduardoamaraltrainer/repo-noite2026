# repo-noite2026

Chave
Para quê
uses
Action do Marketplace (dono/repo@versão), local (./.github/actions/x) ou Docker (docker://imagem)
with
Inputs da action
run
Comandos shell (multilinha com |)
id
Nome para referir steps.<id>.outputs
working-directory / shell
Pasta e shell do comando
continue-on-error / timeout-minutes
Tolerância a falhas e limite de tempo


Função
Corre quando…
success()
Todos os steps/jobs anteriores passaram (padrão)
failure()
Algum anterior falhou
always()
Sempre, inclusive se cancelado
cancelled()
O workflow foi cancelado
!cancelled()
Sempre, exceto se cancelado (preferível a always())
