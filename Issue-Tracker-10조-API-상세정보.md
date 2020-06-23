
# API 요청 주소 : 52.79.207.15:8080

수정할 사항 매우 많아요 요구사항 아무때나 거침없이 말해주삼~~~!!! 
사소한 거라도 요구해주세요~

***


## 1. label 관련 api

 (1) `label 전체 목록 조회` 
  `GET) 52.79.207.15:8080/labels`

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

 (2) `label 생성`
  `POST) 52.79.207.15:8080/labels/create`

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"핑크색",
	"backGroundColor":"빨간색",
	"description":"10조",
	"labelName":"화이팅"
}
```

  (3) `label 수정`
 `PUT) 52.79.207.15:8080/labels/{labelId}/edit`

   body 에 아래와 같은 label 정보를 담아서 request 해야합니다.

```
{
	"textColor":"핑크색",
	"backGroundColor":"빨간색",
	"description":"10조",
	"labelName":"화이팅"
}
```

## 2. Milestone 관련 api

(1) `milestone 전체 목록 조회`
 `GET) 52.79.207.15:8080/milestones`

```

[
	{
		"milestone_id":1,
		"title":"spring 공부",
		"description":"spring 공부하기",
		"dueDate":"2020-06-23 18:05:14.183",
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
		"dueDate":"2020-06-23 18:05:14.188",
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

🐶일부만 수정하고 싶을 경우 수정하고 싶은 필드만 넣어서 보내주시면 됩니다.

(3)`milestone 삭제` `DELETE)52.79.207.15:8080/milestones/{milestoneId}`

## 3. Issue 관련 api

 (1) `issue 생성시 필요한 label, milestone, user 정보 조회`
  `GET) 52.79.207.15:8080/info`


```
{
	"labels":[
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
		{
			"label_id":3,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label3",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":4,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label4",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":5,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label5",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":6,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label6",
			"labelName":"BE",
			"bchecked":false
		}
	],
	"milestones":[
		{
			"milestone_id":1,
			"title":"spring 공부",
			"description":"spring 공부하기",
			"dueDate":"2020-06-23 18:23:45.256",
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
			"dueDate":"2020-06-23 18:23:45.264",
			"opened":false,
			"linkIssues":[
				{
					"id":3,
					"isOpen":false
				}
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
```


(2) `issue 전체 목록 조회`
 `GET) 52.79.207.15:8080/issues`

```
[
	{
		"issue_id":1,
		"title":"eat healthy",
		"content":"eat organic stuff",
		"opened_date":null,
		"closed_date":null,
		"labels":[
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
			{
				"label_id":3,
				"textColor":"#FFFFF3",
				"backGroundColor":"#1E90FF3",
				"description":"testing label3",
				"labelName":"BE",
				"bchecked":false
			}
		],
		"comments":null,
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
		"isOpen":true
	},
	{
		"issue_id":3,
		"title":"eat healthy",
		"content":"eat organic stuff",
		"opened_date":null,
		"closed_date":null,
		"labels":[
			{
				"label_id":1,
				"textColor":"#FFFFF1",
				"backGroundColor":"#1E90FF1",
				"description":"testing label1",
				"labelName":"BE",
				"bchecked":false
			}
		],
		"comments":null,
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
		"isOpen":false
	}
]
```

 (3) `issue 개별 조회`
 `GET) 52.79.207.15:8080/issues/{issueId}`

```
{
	"issue_id":1,
	"title":"eat healthy",
	"content":"eat organic stuff",
	"opened_date":"2020-06-01",
	"closed_date":"2020-06-03",
	"labels":[
		{
			"label_id":1,
			"textColor":"#FFFFF1",
			"backGroundColor":"#1E90FF1",
			"description":"testing label1",
			"labelName":"BE",
			"bchecked":true
		},
		{
			"label_id":2,
			"textColor":"#FFFFF2",
			"backGroundColor":"#1E90FF2",
			"description":"testing label2",
			"labelName":"BE",
			"bchecked":true
		},
		{
			"label_id":3,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label3",
			"labelName":"BE",
			"bchecked":true
		},
		{
			"label_id":4,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label4",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":5,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label5",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":6,
			"textColor":"#FFFFF3",
			"backGroundColor":"#1E90FF3",
			"description":"testing label6",
			"labelName":"BE",
			"bchecked":false
		},
		{
			"label_id":7,
			"textColor":"핑크색",
			"backGroundColor":"빨간색",
			"description":"천사",
			"labelName":"현지",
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
	"isOpen":true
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

(5) `issue 삭제`
 `DELETE) 52.79.207.15:8080/issues/{issueId}`


수정 중 ----