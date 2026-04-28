

print("==Calculadora==")

num1= float(input("Digite o primeiro número:"))
operacao=input("Escolha(+,-,*./):")
num2=float(input("Digite o segundo número:"))

if operacao=="+":
resultado= num1+num2
elif operacao=="-":
resultado= num1-num2
elife operacao=="*":
resultado: num1*num2
elif operacao=="/":
ifnum2!=0:
resultado= num1/num2
else
resultado="Erro: divisão por 0"
else
resultado="Operação inválida"

print("Resultado:",resultado)