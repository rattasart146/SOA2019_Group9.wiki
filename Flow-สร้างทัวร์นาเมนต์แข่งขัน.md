# Service Flow
![](https://i.imgur.com/nMNgYfP.png)
![](https://i.imgur.com/4PC83nx.png)



###  เรียกดูรายชื่อการแข่งขันทั้งหมด
GET /Match

output:
```
[

    {
        "id": "f63a5f2e-32ba-11e9-b210-d663bd873d93",
        "matchname": "KMITL Premier League 2025",
        "owner_username": "wisarut",
        "loaction": "Bangkok",
        "status": "deployed"
    },
    {
        "id": "f63a638e-32ba-11e9-b210-d663bd873d93",
        "matchname": "Pak Chong Game",
        "username": "surasith",
        "location": "Nakhon Ratchasima",
        "status": "registering"
    },

]
```




### แสดงเฉพาะรายการที่เผยแพร่อยู่ 
GET /Category 
/Category/Deploying

output:
```
[
    {
        "id": "f63a5f2e-32ba-11e9-b210-d663bd873d93"
    },
    {
        "id": "f63a638e-32ba-11e9-b210-d663bd873d93"
    },
    {
        "id": "f63a6550-32ba-11e9-b210-d663bd873d93"
    },

]
```



### สร้างการแข่งขันใหม่
Post /Match/New

output:
```
[
    {
        "Match Created"
    }

]
```