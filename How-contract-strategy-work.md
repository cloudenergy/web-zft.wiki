用于配置合同中的租金策略,租金分为日租和月租,日租和月租的一次付清由于只有一个固定金额就不详细说明了,下面主要针对月租进行说明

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

    {
      strategy:{
        freq:{
          interval: 6,
          rent: 1000
        }
      },
      expenses:[
        {
          configId: x,    //电费
          rent: 1.2
          pattern: 'PREPAY'
        },
        {
          configId: x,     //水费
          rent:2
          pattern:'BILL',
          interval: -1
        },
        {
          configId: x,    //家电租金
          rent:100
          pattern:'BILL',
          interval: 0
        },
        {
          configId: x,    //网费
          rent:10
          pattern:'BILL',
          interval: 1
        },
        {
          configId: x,    //押金
          rent:1000
          pattern:'BILL',
          interval: 0
        }
      ]
    }