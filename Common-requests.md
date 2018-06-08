### login

```bash
curl -X POST \
  http://localhost:8000/v1.0/login \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
  "username" : "admin100",
  "password": "5f4dcc3b5aa765d61d8327deb882cf99",
  "keepAlive": 30
}'
```

### create house

```bash
curl -X POST \
  'http://localhost:8000/v1.0/projects/100/houses?houseFormat=SHARE&index=1' \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -H 'Postman-Token: 2652915e-9e4a-4aec-b99f-ae3f6a2be0d8' \
  -d '{"projectId":92182103,"group":"一期/君临阁","building":"一幢","unit":"1单元","roomNumber":2301,"location":{"code":"B0FFFM44SM","divisionId":330102,"name":"新帝朗郡","district":"浙江省杭州市西湖区","address":"钱江路555号","latitude":120.195213,"longitude":30.235099},"layout":{"name":"12","bedRoom":"12","livingRoom":"2","bathRoom":"2","orientation":"E","roomArea":40},"houseFormat":"SHARE","code":"434314","houseKeeper":"212231","community":"121321","currentFloor":1,"totalFloor":4,"config":[4,3]}'
```

### create contract

Get one `roomId` from `http://localhost:8000/v1.0/projects/100/houses?houseFormat=SHARE&index=1`

then replace `{{roomID}}` with specific `roomId`

```bash
curl -X POST \
  http://localhost:8000/v1.0/projects/100/contracts \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -H 'Postman-Token: cd91ae16-e039-4fd4-8289-958b204c41bf' \
  -d '{
        "strategy": {
            "freq": {
                "rent": 10,
                "pattern": "6"
            },
            "bond": 222600
        },
        "expenses": [
            {
                "configId": 2,
                "rent": 100,
                "pattern": "withRent"
            },
            {
                "configId": 3,
                "rent": 20,
                "pattern": "1"
            },
            {
                "configId": 111,
                "rent": 100,
                "pattern": "paidOff"
            },
            {
                "configId": 112,
                "rent": 45000,
                "pattern": "prepaid"
            }
        ],
        
        "roomId": "{{roomID}}",
        "projectId": 980488114,
        "from": 1523599462,
        "to": 1545135462,
        "contractNumber": "",
        "paymentPlan": "F02",
        "signUpTime": 1513599462,
        "user": {
            "accountName": "wangwei",
            "name": "王伟",
            "mobile": "13227882599",
            "documentId": "",
            "documentType": 1,
            "gender": "M"
        }
        }'
```