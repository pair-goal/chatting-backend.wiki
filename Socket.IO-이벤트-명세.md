## event on
### takeMessage
상대방에게서 메세지가 왔을 때 받는 이벤트
``` json
{
  "partnerNickname":"String",
  "messageId": "String",
  "messageContent": "String"
}
```


## event emit
### sendMessage
상대방에게 메세지를 전송할 때 보내는 이벤트
``` json
{
  "partnerNickname": "String",
  "messageContent": "String"
}
```