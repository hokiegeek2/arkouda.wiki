```
ints = ak.randint(low=0, high=10000, size=2000000)
ints_two = ak.randint(low=0, high=10000, size=2000000)
%time ak.argsort(ints)
%time ak.GroupBy(ints)
%time ak.coargsort([ints,ints_two])
```

# Arkouda on Kubernetes

![image](https://user-images.githubusercontent.com/10785153/232496015-41750ede-988c-4b8e-bef8-3e8db159c985.png)

# Arkouda on Slurm

![image](https://user-images.githubusercontent.com/10785153/232494301-93fca13b-a2c6-4c4e-a95f-3736dca789fa.png)

