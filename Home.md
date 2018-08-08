Welcome to the Guess-the-no. wiki!

#python code

import random;

print('''Welcome to Guess the Number. \nEverytime you run this program a random number will be selected. \n All you've to do is to guess it.\n Press 0 or a negative integer to exit.''')

n=random.randint(1,100)
a=n+1
while a!=n:
    a=int(input("Guess the number:"))
    if a<=0:
        print("Sorry! Better luck next time.")
        break;
    
        break;
    elif a>n:
        print("Too large.")

    elif a<n:
        print("Too small.")
        
else:
    print("Congratulations, you're right.")


print("Bye.")
