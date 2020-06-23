
###  API 요청 주소 : 52.79.207.15:8080


***


1. label 관련 api

 > label 전체 목록 조회
 - GET) 52.79.207.15:8080/labels

```
[
	{
		"label_id":1,
		"textColor":"#FFFFF1",
		"backGroundColor":"#1E90FF1",
		"description":"testing label1",
		"labelName":"BE",
		"bchecked":false
	},
	{
		"label_id":2,
		"textColor":"#FFFFF2",
		"backGroundColor":"#1E90FF2",
		"description":"testing label2",
		"labelName":"BE",
		"bchecked":false
	}, 
                 ... 생략

	{
		"label_id":6,
		"textColor":"#FFFFF3",
		"backGroundColor":"#1E90FF3",
		"description":"testing label6",
		"labelName":"BE",
		"bchecked":false
	}
]
```

 > label 생성
 - POST) 52.79.207.15:8080/labels/create

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"핑크색",
	"backGroundColor":"빨간색",
	"description":"10조",
	"labelName":"화이팅"
}
```

  > label 수정
 - PUT) 52.79.207.15:8080/labels/{labelId}/edit

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"핑크색",
	"backGroundColor":"빨간색",
	"description":"10조",
	"labelName":"화이팅"
}
```



