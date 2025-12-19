# averege-list-of-no
n=int(input("Enter the limit "))
s=0
for i in range(1,n+1):
    print("Enter ",i,end='')
    a=int(input("th number :"))
    s=s+a
avg=s/n
print("The sum of entered numbers :",s)
print("The Average of entered numbers :",avg)



OUTPUT

Enter the limit 15
Enter  1th number :13
Enter  2th number :28
Enter  3th number :15
