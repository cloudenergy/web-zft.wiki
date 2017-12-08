现在有如下租费设置

    前提：
        1：以下金额单位均为元
    起租/退租: 2017-01-01/2017-12-31 (1年)
    租金：
        常规租金： 1000/月 6月一付
    附加加费:
        电费：1.2/度 预付费
        水费：2/月 随租金付
        家电租金：100 一次付清
        网费: 10/月 1月一付
    常规押金: 1000

则有配置
```javascript
    {
      "strategy" :{
        "freq":{
          "pattern": "6",
          "rent": 1000
        }
      },
      "expenses":[
        {
          "configId": 298,    //电费
          "rent": 1.2,
          "pattern": "prepaid"
        },
        {
          "configId": 299,     //水费
          "rent":2,
          "pattern": "withRent"
        },
        {
          "configId": 331,    //家电租金
          "rent":100,
          "pattern":"prepaid"
        },
        {
          "configId": 332,    //网费
          "rent":10,
          "pattern":"1",
          
        },
        {
          "configId": 333,    //押金
          "rent":1000,
          "pattern":"paidOff",
          
        }
      ]
    }
```