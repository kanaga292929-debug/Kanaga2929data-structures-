# String-a reverse panna Oru simple Python code:

def reverse_string(input_str):
    stack = []
    
    # 1. Ella letters-aiyum Stack-kulla poduvom (Push)
    for char in input_str:
        stack.append(char)
        
    reversed_str = ""
    
    # 2. Stack-la irunthu letters-ai eduppom (Pop)
    # LIFO-nu solra maari, last-a ulla vantha letter first-a veliya varum
    while len(stack) > 0:
        reversed_str += stack.pop()
        
    return reversed_str

# Test panni paakalam
word = "HELLO"
print("Input:", word)
print("Output:", reverse_string(word))
# Kanaga2929data-structures-
