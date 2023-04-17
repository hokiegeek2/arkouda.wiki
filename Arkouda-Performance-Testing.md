```
ints = ak.randint(low=0, high=10000, size=2000000)
ints_two = ak.randint(low=0, high=10000, size=2000000)
%time ak.argsort(ints)
%time ak.GroupBy(ints)
%time ak.coargsort([ints,ints_two])
```

# Arkouda on Kubernetes

![image](https://user-images.githubusercontent.com/10785153/232496015-41750ede-988c-4b8e-bef8-3e8db159c985.png)

![image](https://user-images.githubusercontent.com/10785153/232529334-c3edd2a0-c685-492b-93bb-3378b3c19910.png)

![image](https://user-images.githubusercontent.com/10785153/232529615-59e651ac-dc1c-4c53-892e-d7d151529f96.png)

# Arkouda on Slurm

![image](https://user-images.githubusercontent.com/10785153/232494301-93fca13b-a2c6-4c4e-a95f-3736dca789fa.png)

![image](https://user-images.githubusercontent.com/10785153/232538932-ada26157-1eb5-4452-9250-6a1d8611dfdb.png)

![image](https://user-images.githubusercontent.com/10785153/232542966-092f7072-3c3f-4dc9-a92c-066eb5e2aaff.png)

