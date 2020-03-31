# Application

## Create Application

**Endpoint**: POST - http://localhost:8080/api/v1/applications

**Description**: N/A

#### Header
```
{
	Authorization: Bearer 
	Content-Type: application/json; charset=utf-8
}
```


#### Body
```
{
	"QuotationId": "5e8359a0f2f2d8c751c92b39"
}
```

#### Response
```http
HTTP/1.1 201 Created
Date: Tue, 31 Mar 2020 15:06:46 GMT
Content-Length: 0
Connection: close
```

## Get My Applications

**Endpoint**: GET - http://localhost:8080/api/v1/applications?type=APPLY

**Description**: N/A

#### Header
```
{
	Authorization: Bearer 
}
```


#### Body
```

```

#### Response

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Tue, 31 Mar 2020 15:10:18 GMT
Content-Length: 1499
Connection: close

[
  {
    "id": "5e835c86b56e6a0b08fe28f3",
    "applicant": {
      "id": "5e7f655673cacb3ab13f572a",
      "nickname": "张豆",
      "switchFriendCode": "SW-1234-1234-1234"
    },
    "quotationId": "5e8359a0f2f2d8c751c92b39",
    "quotationType": "FRIENDS",
    "reviewerId": "5e82ffb52fc4557c9d343b46",
    "reviewerNickname": "张豆",
    "passCode": "",
    "switchFriendCode": "SW-1234-1234-1234",
    "status": "ACCEPT",
    "lastModified": "2020-03-31T15:06:46.379Z"
  }
]
```

## Update Application

**Endpoint**: PUT - http://localhost:8080/api/v1/applications/5e835c86b56e6a0b08fe28f3

**Description**: N/A

#### Header
```
{
	Authorization: Bearer 
	Content-Type: application/json; charset=utf-8
}
```


#### Body
```
{
	"status": "ACCEPT",
	"switchFriendCode": "SW-1234-1234-1234"
}
```

#### Response
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Tue, 31 Mar 2020 15:09:45 GMT
Content-Length: 2
Connection: close
```

