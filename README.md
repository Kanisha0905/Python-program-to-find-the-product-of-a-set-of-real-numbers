# Python-program-to-find-the-product-of-a-set-of-real-numbers
i = 0
product = 1
count = int(input("Enter the number of real numbers: "))
for i in range(count):
    x = float(input("Enter a real number: "))
    product = product * x
print("The product of the numbers is: ", product)

Enter the number of real numbers: 3
Enter a real number: 2
Enter a real number: 4
Enter a real number: 1.5
The product of the numbers is:  12.0
