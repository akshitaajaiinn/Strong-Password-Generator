
[password_generator.py](https://github.com/user-attachments/files/31100260/password_generator.py)


import string
import random
if __name__ == "__main__":
    s1 = string.ascii_lowercase
    s2 = string.ascii_uppercase
    s3=string.digits 
    s4 = string.punctuation
    print("==================WELCOME TO THE PASSWORD GENERATOR==================")
    passlen= int(input("Kindly Enter The Length Of The Password: "))
    s= []
    s.extend(list(s1))
    s.extend(list(s2))
    s.extend(list(s3))
    s.extend(list(s4))
    random.shuffle(s)
    print("Your Generated Password Is:")
    print("".join(s[0:passlen]))
    print("==================PASSWORD IS GENERATED SUCCESSFULLY==================")



    
