# sample-calculator-programme
num1 = int(input("Enter first number:"))
num2 = int(input("Enter second number:"))
operator = input("Enter the operator:")

if operator == "+":
    print("Addition of two numbers:",num1+num2)
elif operator == "-":
     print("subtraction of two numbers:",num1-num2)
elif operator == "*":
     print("multiplication of two numbers:",num1*num2)
elif operator == "/":
     print("divison of two numbers:",num1/num2)
else:
     print("Entered operator is invalid:")
print("code is ended here")
