### Tables:
1. User: Name String, ID(Uniform & String), ResignFlag(default is false)
2. Praise: Id increment, OwnerID (this refers to user ID), ReceivierID(This also refers to User ID), Content String, PraiseDate DateTime
3. DailyNote: Id increment, OwnerID(this refers to user ID), Note String, Date DateTime

**Use Entity Framework to interact with SQL, Design this tables as classes under Domain folder **