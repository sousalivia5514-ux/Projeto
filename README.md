# Leitura dos dados
alunos = int(input("Quantidade de alunos: "))
monitores = int(input("Quantidade de monitores: "))
convidados = int(input("Quantidade de convidados: "))

# Cálculo do total de pessoas
total_pessoas = alunos + monitores + convidados

# Verificações
if convidados > 20:
    print("Quantidade de convidados excede o limite de 20.")
elif total_pessoas > 100:
    print("Não há ingressos suficientes para todas as pessoas.")
else:
    print("Todos podem participar do evento!")
    print("Total de pessoas:", total_pessoas)
