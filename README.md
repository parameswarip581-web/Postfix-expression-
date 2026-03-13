# Postfix-expression-
Practice program 
stack = []
expression = "23+5*"
for ch in expression:
    if ch.isdigit():       stack.append(int(ch))   
    else:
        b = stack.pop()
        a = stack.pop()
        if ch == '+':
            stack.append(a + b)
        elif ch == '-':
            stack.append(a - b)
        elif ch == '*':
            stack.append(a * b)
        elif ch == '/':
            stack.append(a / b)
print "Postfix Expression:", expression
print "Result:", stack.pop()
Output:
Postfix Expression: 23+5*
Result: 25
