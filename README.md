# Find-the-Largest-Number
n = int(input("Enter the limit: "))
largest = -9999999999

for i in range(1, n + 1):
    print("Enter", i, end=" ")
    a = int(input("th number: "))
    if a > largest:
        largest = a

print("Largest no. is:", largest)
output;
Largest no. is : 89
