# This program will act as a simplified calculator

# Import math 
import math


# Calculator functions

# adds two numbers
def add_numbers(first_number, second_number):
    answer = first_number + second_number
    return answer


# subtracts the second number from the first number
def subtract_numbers(first_number, second_number):
    answer = first_number - second_number
    return answer


# multiplies two numbers
def multiply_numbers(first_number, second_number):
    answer = first_number * second_number
    return answer


# divides the first number by the second number
def divide_numbers(first_number, second_number):
    answer = first_number / second_number
    return answer


# Inform user of the purpose
print("This program will perform addition, subtraction,")
print("multiplication, and division.")


# Valid operations list
valid_operations_list = ["+", "-", "*", "/"]


# Run until the user decides to quit the program
while True:

    # operation or to quit
    operation = input(
        "Enter an operation (+, -, *, /) or Q to quit: "
    )

    # End the program if the user enters Q
    if operation.upper() == "Q":
        print("You have used the calculator.")
        break

    # Check if the operation is valid
    if operation in valid_operations_list:

        # the first number
        num1 = input("Enter first number: ")

        # first number is numeric
        while not num1.replace(".", "", 1).isdigit():
            print("The first number must be numeric.")
            num1 = input("Enter the first number again: ")

        # Ask the user to enter the second number
        num2 = input("Enter the second number: ")

        # second number is numeric
        while not num2.replace(".", "", 1).isdigit():
            print("The second number must be numeric.")
            num2 = input("Enter the second number again: ")

        # String values into floats
        num1 = float(num1)
        num2 = float(num2)

        # call the addition function
        if operation == "+":
            answer = add_numbers(num1, num2)
            print(f"The answer is {answer:.2f}")

        # call the subtraction function
        elif operation == "-":
            answer = subtract_numbers(num1, num2)
            print(f"The answer is {answer:.2f}")

        # Call the multiplication function
        elif operation == "*":
            answer = multiply_numbers(num1, num2)
            print(f"The answer is {answer:.2f}")

        # Check for zero before calling the division function
        elif operation == "/":
            if num2 == 0:
                print("Unable to divide by zero.")
            else:
                answer = divide_numbers(num1, num2)
                print(f"The answer is {answer:.2f}")

    # operation is not valid
    else:
        print("That is not a valid operation.")

    # blank line
    print()
    
