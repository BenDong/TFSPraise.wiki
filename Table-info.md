### Tables:
1. Employee: Name String, ID(Uniform & String), ResignFlag(default is false)
2. Praise: OwnerID (this refers to Employee ID), ReceivierID(This also refers to User ID), Content String, PraiseDate DateTime
3. Blog: OwnerID(this refers to Employee ID), Content String, Date DateTime

**Use Entity Framework to interact with SQL, Design this tables as classes under Domain folder **