# 2.กรอกข้อมูลที่จำเป็น เพื่อสมัครเข้าแข่งขัน
![](https://i.imgur.com/B0t3NnS.jpg)
# Service Flow
![](https://i.imgur.com/wdBn1xi.png?1)

Service
![](https://i.imgur.com/qCAs2wh.png?1)

### เรียกดูรายชื่อการแข่งขันทั้งหมด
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
    }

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
    }

]
```

### แสดงรายละเอียดการแข่งที่เลือก
GET /Match/id

output:
```
[
    {
        "matchname": "Pak Chong Game",
        "username": "surasith",
        "location": "Nakhon Ratchasima",
        "status": "registering"
        "current_team_joined": "3",
        "available_slots": "1"
    }

]
```

### แสดงข้อมูลที่ใช้สมัครเข้าร่วมแข่ง
GET /User/id

output:
```
[
    {
        "teamname": "tao tong",
        "age": "16",
        "phone": "0843315559",
        "email": "Taotao@gmail.com"
        "participated": {"Somsak",
                         "Somsri",
                         "Somluk"
                        },
        "birthdate": {"13-Oct-2003",
                      "20-Jan-2003",
                      "1-Feb-2003"
                     }
    }

]
```

### สมัครเข้าร่วมแข่ง
POST /User/id/Match/new

output:
```
[
    {
        "participate registered"
    }

]
```

