# Convert-degree-to-fahrenheit-and-fahrenheit-to-degree-on-the-basis-of-user-input.
x= input("Enter 'C' for entering Celsius and 'F' for entering fahrenheit.")

if x=='C':

    c= float(input("Enter Celsius: "))

elif x =='F':
 
    f= float(input("Enter farhanhite :"))

else:

    print("Enter correct value after running the program again")

def conversionctof(): 
 
    f= 9/5 * (c) + 32 
    return f

def conversionftoc(): 

    c=5/9 * (f- 32) 
    return c

if x =='C':

    a=conversionctof() 
    print("In fahrenheit", a)

elif x =='F':

    b = conversionftoc() 
    print("In Celsius:", b)
