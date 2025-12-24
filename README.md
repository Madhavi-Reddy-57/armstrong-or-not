# armstrong-or-not
def armstrong number(n):    total=0    a=n    while n>0      rem=n%10    while rem>10         fact=fact*rem         rem=rem-1    total=total+rem    n=n//10    if a==total         return("armstrong number:") else:     return("not a armstrong number") n=int(input("enter a number:")) print(armStrongNumber(n))
