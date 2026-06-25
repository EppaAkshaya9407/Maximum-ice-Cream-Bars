# Maximum-ice-Cream-Bars
costs=list(map(int,input("Enter ice cream costs:").split()))
coins=int(input("Enter number of coins:"))
r=sorted(costs)
c=0
res=0
n=len(r)
for i in range(n):
    c+=r[i]
    if c>coins:
        print("Maximum ice creams that can be bought:",res)
        break
    res+=1
else:
    print("Maximum ice creams that can be bought:",res)
