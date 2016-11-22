### Tables:
1. Employee: Name String, ID(Uniform & String), ResignFlag(default is false)
2. Praise: OwnerID (this refers to Employee ID), ReceivierID(This also refers to User ID), Content String, PraiseTime DateTime
3. Blog: OwnerID(this refers to Employee ID), Content String, Date BlogTime

**Use Entity Framework to interact with SQL, Design this tables as classes under Domain folder **