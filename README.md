# Hello-cs50
testing github for cs50 
def calculator(a, b, operation):
    if operation == "+":
        return a + b
    elif operation == "-":
        return a - b
    elif operation == "*":
        return a * b
    elif operation == "/":
        if b == 0:
            return "Error: Division by zero"
        return a / b
    else:
        return "Invalid operation"

# Test cases
print(calculator(10, 5, "+"))  # Expected: 15
print(calculator(10, 5, "-"))  # Expected: 5
print(calculator(10, 5, "*"))  # Expected: 50
print(calculator(10, 0, "/"))  # Expected: Error: Division by zero
