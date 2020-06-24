
# API 요청 주소 : 52.79.207.15:8080

수정할 사항 매우 많아요 요구사항 아무때나 거침없이 말해주삼~~~!!! 
사소한 거라도 요구해주세요~

***


## 1. label 관련 api

 (1) `label 전체 목록 조회` 
  `GET) 52.79.207.15:8080/labels`

```
{
	"httpStatus":"OK",
	"message":"Requested Successfully",
	"data":[
		{
			"label_id":1,
			"textColor":"#fff",
			"backGroundColor":"rgb(203,92,208)",
			"description":"testing label1",
			"labelName":"group 10 is the best",
			"bchecked":false
		},
		{
			"label_id":2,
			"textColor":"#fff",
			"backGroundColor":"rgb(254,40,119)",
			"description":"testing label2",
			"labelName":"XP is beyond silver",
			"bchecked":false
		}
	]
}
```

 (2) `label 생성`
  `POST) 52.79.207.15:8080/labels`

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"핑크색",
	"backGroundColor":"빨간색",
	"description":"10조",
	"labelName":"화이팅"
}
```

### 라벨 생성 성공 후 Response
```
{
	"httpStatus":"OK",
	"message":"Label has been added",
	"data":{
		"label_id":6,
		"textColor":"핑크색",
		"backGroundColor":"빨간색",
		"description":"10조",
		"labelName":"화이팅",
		"bchecked":false
	}
}
```

  (3) `label 수정`
 `PUT) 52.79.207.15:8080/labels/{labelId}`

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"바꿔줘",
	"backGroundColor":"파란색",
	"description":"10조",
	"labelName":"라벨네임변경"
}
```

### 라벨 수정 성공 후 Response

```
{
    "httpStatus": "OK",
    "message": "label has been edited",
    "data": {
        "label_id": 6,
        "textColor": "바꿔줘",
        "backGroundColor": "파란색",
        "description": "10조",
        "labelName": "라벨네임변경",
        "bchecked": false
    }
}
```


## 2. Milestone 관련 api

(1) `milestone 전체 목록 조회`
 `GET) 52.79.207.15:8080/milestones`

```
{
	"httpStatus":"OK",
	"message":"Requested Successfully",
	"data":[
		{
			"milestone_id":1,
			"title":"spring 공부",
			"description":"spring 공부하기",
			"dueDate":"2020-06-24 22:55:35.577",
			"opened":true,
			"linkIssues":[
				{
					"id":1,
					"isOpen":true
				},
				{
					"id":2,
					"isOpen":true
				}
			],
			"bchecked":false
		},
		{
			"milestone_id":2,
			"title":"java 공부",
			"description":"java 공부하기",
			"dueDate":"2020-06-24 22:55:35.583",
			"opened":false,
			"linkIssues":[
				{
					"id":3,
					"isOpen":false
				}
			],
			"bchecked":false
		}
	]
}
```

(1.5) `milestone 생성`
`POST)52.79.207.15:8080/milestones`

**요청 형식** 

```
{
	"title" : "마일스톤 생성",
	"description": "상세 정보",
        "dueDate": "2020-06-11T12:48:28+09:00"
}
```

### 마일스톤 생성 성공 후 Response

```
{
	"httpStatus":"OK",
	"message":"Milestone has been created",
	"data":{
		"milestone_id":4,
		"title":"마일스톤 수정",
		"description":"상세 정보 수정",
		"dueDate":"2020-06-11 12:48:28",
		"opened":false,
		"linkIssues":[

		],
		"bchecked":false
	}
}
```


(2)`milestone 수정`
`PUT)52.79.207.15:8080/milestones/{milestoneId}`

**요청 형식** 

```
{
	"title" : "마일스톤 수정",
	"description": "상세 정보 수정",
        "dueDate": "2020-06-11T12:48:28+09:00"
}
```

### 마일스톤 수정 성공 후 Response
```
{
	"httpStatus":"OK",
	"message":"Milestone has been edited",
	"data":{
		"milestone_id":4,
		"title":"마일스톤 수정",
		"description":"상세 정보 수정",
		"dueDate":"2020-06-11 12:48:28",
		"opened":false,
		"linkIssues":[

		],
		"bchecked":false
	}
}
```

🐶일부만 수정하고 싶을 경우 수정하고 싶은 필드만 넣어서 보내주시면 됩니다.

(3)`milestone 삭제` `DELETE)52.79.207.15:8080/milestones/{milestoneId}`

## 3. Issue 관련 api

 (1) `issue 생성시 필요한 label, milestone, user 정보 조회`
  `GET) 52.79.207.15:8080/info`


```
{
	"httpStatus":"OK",
	"message":"Requested Successfully",
	"data":{
		"labels":[
			{
				"label_id":1,
				"textColor":"#fff",
				"backGroundColor":"rgb(203,92,208)",
				"description":"testing label1",
				"labelName":"group 10 is the best",
				"bchecked":false
			},
			{
				"label_id":6,
				"textColor":"바꿔줘",
				"backGroundColor":"파란색",
				"description":"10조",
				"labelName":"라벨네임변경",
				"bchecked":false
			}
		],
		"milestones":[
			{
				"milestone_id":1,
				"title":"spring 공부",
				"description":"spring 공부하기",
				"dueDate":"2020-06-24 22:55:35.577",
				"opened":true,
				"linkIssues":[
					{
						"id":1,
						"isOpen":true
					},
					{
						"id":2,
						"isOpen":true
					}
				],
				"bchecked":false
			},
			{
				"milestone_id":2,
				"title":"java 공부",
				"description":"java 공부하기",
				"dueDate":"2020-06-24 22:55:35.583",
				"opened":false,
				"linkIssues":[
					{
						"id":3,
						"isOpen":false
					}
				],
				"bchecked":false
			},
			{
				"milestone_id":3,
				"title":"더워",
				"description":"java 공부하기",
				"dueDate":"2020-06-24 22:55:35.583",
				"opened":false,
				"linkIssues":[

				],
				"bchecked":false
			},
			{
				"milestone_id":4,
				"title":"마일스톤 수정",
				"description":"상세 정보 수정",
				"dueDate":"2020-06-11 12:48:28",
				"opened":false,
				"linkIssues":[

				],
				"bchecked":false
			}
		],
		"users":[
			{
				"user_id":"1",
				"name":"bohyeon",
				"url":"https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
				"bchecked":false
			},
			{
				"user_id":"2",
				"name":"xp",
				"url":"https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
				"bchecked":false
			}
		]
	}
}
```


(2) `issue 전체 목록 조회`
 `GET) 52.79.207.15:8080/issues`

```
{
	"httpStatus":"OK",
	"message":"Requested Successfully",
	"data":[
		{
			"issue_id":1,
			"title":"eat healthy",
			"content":"eat organic stuff",
			"opened_date":"2020-06-11T12:48:28+09:00",
			"closed_date":"tbd",
			"labels":[
				{
					"label_id":1,
					"textColor":"#fff",
					"backGroundColor":"rgb(203,92,208)",
					"description":"testing label1",
					"labelName":"group 10 is the best",
					"bchecked":false
				},
				{
					"label_id":2,
					"textColor":"#fff",
					"backGroundColor":"rgb(254,40,119)",
					"description":"testing label2",
					"labelName":"XP is beyond silver",
					"bchecked":false
				},
				{
					"label_id":3,
					"textColor":"#fff",
					"backGroundColor":"rgb(86,185,42)",
					"description":"testing label3",
					"labelName":"Hoi is Korean tiger",
					"bchecked":false
				}
			],
			"numberOfComments":2,
			"assignees":[
				{
					"user_id":"1",
					"name":"bohyeon",
					"url":"https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
					"bchecked":false
				}
			],
			"milestone":{
				"milestone_id":1,
				"title":"spring 공부",
				"description":null,
				"dueDate":null,
				"opened":null,
				"linkIssues":null,
				"bchecked":false
			},
			"author":"bohyeon",
			"isOpen":true
		},
		{
			"issue_id":2,
			"title":"eat healthy",
			"content":"eat organic stuff",
			"opened_date":"2020-06-11T12:48:28+09:00",
			"closed_date":"tbd",
			"labels":[
				{
					"label_id":1,
					"textColor":"#fff",
					"backGroundColor":"rgb(203,92,208)",
					"description":"testing label1",
					"labelName":"group 10 is the best",
					"bchecked":false
				},
				{
					"label_id":2,
					"textColor":"#fff",
					"backGroundColor":"rgb(254,40,119)",
					"description":"testing label2",
					"labelName":"XP is beyond silver",
					"bchecked":false
				},
				{
					"label_id":3,
					"textColor":"#fff",
					"backGroundColor":"rgb(86,185,42)",
					"description":"testing label3",
					"labelName":"Hoi is Korean tiger",
					"bchecked":false
				}
			],
			"numberOfComments":1,
			"assignees":[

			],
			"milestone":{
				"milestone_id":1,
				"title":"spring 공부",
				"description":null,
				"dueDate":null,
				"opened":null,
				"linkIssues":null,
				"bchecked":false
			},
			"author":"bohyeon",
			"isOpen":true
		},
		{
			"issue_id":3,
			"title":"eat healthy",
			"content":"eat organic stuff",
			"opened_date":"2020-06-11T12:48:28+09:00",
			"closed_date":"tbd",
			"labels":[
				{
					"label_id":1,
					"textColor":"#fff",
					"backGroundColor":"rgb(203,92,208)",
					"description":"testing label1",
					"labelName":"group 10 is the best",
					"bchecked":false
				}
			],
			"numberOfComments":1,
			"assignees":[

			],
			"milestone":{
				"milestone_id":2,
				"title":"java 공부",
				"description":null,
				"dueDate":null,
				"opened":null,
				"linkIssues":null,
				"bchecked":false
			},
			"author":"bohyeon",
			"isOpen":false
		}
	]
}
```

 (3) `issue 개별 조회`
 `GET) 52.79.207.15:8080/issues/{issueId}`

```
{
	"httpStatus":"OK",
	"message":"Requested Successfully",
	"data":{
		"issue_id":1,
		"title":"eat healthy",
		"content":"eat organic stuff",
		"opened_date":"2020-06-11T12:48:28+09:00",
		"closed_date":"tbd",
		"labels":[
			{
				"label_id":1,
				"textColor":"#fff",
				"backGroundColor":"rgb(203,92,208)",
				"description":"testing label1",
				"labelName":"group 10 is the best",
				"bchecked":true
			},
			{
				"label_id":2,
				"textColor":"#fff",
				"backGroundColor":"rgb(254,40,119)",
				"description":"testing label2",
				"labelName":"XP is beyond silver",
				"bchecked":true
			},
			{
				"label_id":3,
				"textColor":"#fff",
				"backGroundColor":"rgb(86,185,42)",
				"description":"testing label3",
				"labelName":"Hoi is Korean tiger",
				"bchecked":true
			},
			{
				"label_id":4,
				"textColor":"#fff",
				"backGroundColor":"rgb(118,148,231)",
				"description":"testing label4",
				"labelName":"Taek is TaekSin",
				"bchecked":false
			},
			{
				"label_id":5,
				"textColor":"#000",
				"backGroundColor":"rgb(128,177,104)",
				"description":"testing label5",
				"labelName":"Ellie is Alligator",
				"bchecked":false
			},
			{
				"label_id":6,
				"textColor":"바꿔줘",
				"backGroundColor":"파란색",
				"description":"10조",
				"labelName":"라벨네임변경",
				"bchecked":false
			}
		],
		"comments":[
			{
				"writer":"bohyeon",
				"description":"호텔 신라 코딩"
			},
			{
				"writer":"bohyeon",
				"description":"호텔 신라 코딩?"
			}
		],
		"numberOfComments":2,
		"assignees":[
			{
				"user_id":"1",
				"name":"bohyeon",
				"url":"https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
				"bchecked":false
			}
		],
		"milestone":{
			"milestone_id":1,
			"title":"spring 공부",
			"description":null,
			"dueDate":null,
			"opened":null,
			"linkIssues":null,
			"bchecked":false
		},
		"author":"bohyeon",
		"isOpen":true
	}
}
```

 (4) `issue 생성`
 `POST) 52.79.207.15:8080/issues`
 
  `아래와 같이 body 에 값을 넣은 후 request 해주셔야합니다. 라벨이나 assignee가 없으면 [] 빈 배열을 보내주세요`

```
{
    "title" : "핑크색",
    "content" : "빨간색",
    "openedDate" : "10조",
    "milestoneId" : 1,
    "authorId" : 1,
    "labelIds" : [1, 2, 3],
    "assigneeIds" : [1]
}
```

```

{
	"httpStatus":"OK",
	"message":"Issue has been created",
	"data":{
		"issue_id":5,
		"title":"핑크색",
		"content":"빨간색",
		"opened_date":"10조",
		"closed_date":"tbd",
		"labels":[
			{
				"label_id":1,
				"textColor":"#fff",
				"backGroundColor":"rgb(203,92,208)",
				"description":"testing label1",
				"labelName":"group 10 is the best",
				"bchecked":true
			},
			{
				"label_id":2,
				"textColor":"#fff",
				"backGroundColor":"rgb(254,40,119)",
				"description":"testing label2",
				"labelName":"XP is beyond silver",
				"bchecked":true
			},
			{
				"label_id":3,
				"textColor":"#fff",
				"backGroundColor":"rgb(86,185,42)",
				"description":"testing label3",
				"labelName":"Hoi is Korean tiger",
				"bchecked":true
			},
			{
				"label_id":4,
				"textColor":"#fff",
				"backGroundColor":"rgb(118,148,231)",
				"description":"testing label4",
				"labelName":"Taek is TaekSin",
				"bchecked":false
			},
			{
				"label_id":5,
				"textColor":"#000",
				"backGroundColor":"rgb(128,177,104)",
				"description":"testing label5",
				"labelName":"Ellie is Alligator",
				"bchecked":false
			},
			{
				"label_id":6,
				"textColor":"바꿔줘",
				"backGroundColor":"파란색",
				"description":"10조",
				"labelName":"라벨네임변경",
				"bchecked":false
			}
		],
		"comments":[

		],
		"numberOfComments":0,
		"assignees":[
			{
				"user_id":"1",
				"name":"bohyeon",
				"url":"https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
				"bchecked":false
			}
		],
		"milestone":{
			"milestone_id":1,
			"title":"spring 공부",
			"description":null,
			"dueDate":null,
			"opened":null,
			"linkIssues":null,
			"bchecked":false
		},
		"author":"bohyeon",
		"isOpen":true
	}
}
```


(5) `issue 삭제`
 `DELETE) 52.79.207.15:8080/issues/{issueId}`

```
{
    "httpStatus": "OK",
    "message": "issue has been deleted"
}
```


(5) `issue 수정`
 `PUT) 52.79.207.15:8080/issues/{issueId}`

### Request   바꾸지 않는 항목도 넣어주시고 바꾸고 싶은 항목은 변경하여 넣어주세요
```
{
    "title" : "바꾼타이틀",
    "content" : "바꾼내용",
    "openedDate" : "10조",
    "milestoneId" : 1,
    "authorId" : 1,
    "labelIds" : [1, 2, 3],
    "assigneeIds" : [1]
}
```

### Response

```

{
    "httpStatus": "OK",
    "message": "Updated Successfully",
    "data": {
        "issue_id": 2,
        "title": "바뀌어라얍",
        "content": "빨간색",
        "opened_date": "2020-06-11T12:48:28+09:00",
        "closed_date": "tbd",
        "labels": [
            {
                "label_id": 1,
                "textColor": "#fff",
                "backGroundColor": "rgb(203,92,208)",
                "description": "testing label1",
                "labelName": "group 10 is the best",
                "bchecked": true
            },
            {
                "label_id": 2,
                "textColor": "#fff",
                "backGroundColor": "rgb(254,40,119)",
                "description": "testing label2",
                "labelName": "XP is beyond silver",
                "bchecked": true
            },
            {
                "label_id": 3,
                "textColor": "#fff",
                "backGroundColor": "rgb(86,185,42)",
                "description": "testing label3",
                "labelName": "Hoi is Korean tiger",
                "bchecked": true
            },
            {
                "label_id": 4,
                "textColor": "#fff",
                "backGroundColor": "rgb(118,148,231)",
                "description": "testing label4",
                "labelName": "Taek is TaekSin",
                "bchecked": false
            },
            {
                "label_id": 5,
                "textColor": "#000",
                "backGroundColor": "rgb(128,177,104)",
                "description": "testing label5",
                "labelName": "Ellie is Alligator",
                "bchecked": false
            },
            {
                "label_id": 6,
                "textColor": "바꿔줘",
                "backGroundColor": "파란색",
                "description": "10조",
                "labelName": "라벨네임변경",
                "bchecked": false
            }
        ],
        "comments": [
            {
                "writer": "bohyeon",
                "description": "호텔 신라 코딩2"
            }
        ],
        "numberOfComments": 1,
        "assignees": [
            {
                "user_id": "1",
                "name": "bohyeon",
                "url": "https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
                "bchecked": false
            },
            {
                "user_id": "1",
                "name": "bohyeon",
                "url": "https://avatars3.githubusercontent.com/u/52371228?s=460&u=a8d3d9d22c8a07e5393f265f211585f1a956f3d8&v=4",
                "bchecked": false
            }
        ],
        "milestone": {
            "milestone_id": 1,
            "title": "spring 공부",
            "description": null,
            "dueDate": null,
            "opened": null,
            "linkIssues": null,
            "bchecked": false
        },
        "author": "bohyeon",
        "isOpen": true
    }
}
```
