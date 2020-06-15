# Layout 위주의 구현

## 공동 작업 사항
- Project 진행을 위한 초기 환경 구성
- 적용하고 싶은 기술을 공유
- Component 단위로 작업을 분류해서 구성하는 만큼 자주 스크럼을 통해 코드 공유

## View 진행 현황
- 로그인 화면
![로그인화면](https://user-images.githubusercontent.com/58316983/84471478-5f40c500-acc0-11ea-89f4-779306174828.PNG)

## Taek
- Milestones Component
  - Milestones 목록 화면
![마일스톤목록](https://user-images.githubusercontent.com/58316983/84471480-6071f200-acc0-11ea-9f78-901851634c5d.PNG)
  - Milestones 생성 화면
![마일스톤생성](https://user-images.githubusercontent.com/58316983/84471487-623bb580-acc0-11ea-8140-082ed9394b2e.PNG)
  - Milestones 수정 화면
![마일스톤수정](https://user-images.githubusercontent.com/58316983/84471488-62d44c00-acc0-11ea-8c2d-ee3e469f5b11.PNG)

- Issues Component
  - Issues 목록 화면
![이슈목록화면](https://user-images.githubusercontent.com/58316983/84667314-23765b80-af5d-11ea-8965-c9c1f83cd9f2.PNG)



## hoi
- Label Component 구현
- debounce 처리
- 사용자가 직접 16진수를 사용해서 Color를 선택할 수 있도록 구현
- Random Color Picker Button 구현
- Label item이 없을 때 안내 문구 구현

### Label Component 진행 현황 (2020-06-12)

![GIF 2020-06-12 오후 3-17-03](https://user-images.githubusercontent.com/49897409/84471484-623bb580-acc0-11ea-8433-cd50b016154c.gif)

### Label Create , Edit 화면
![Screenshot 2020-06-12 at 15 23 33](https://user-images.githubusercontent.com/49897409/84471661-c199c580-acc0-11ea-9c07-331ad7c7ff51.jpg)

### 사용할 수 없는 Color에 대한 Error 처리
![Screenshot 2020-06-12 at 15 25 06](https://user-images.githubusercontent.com/49897409/84471760-fad23580-acc0-11ea-8f29-817bd28f906f.jpg)

## Issues Component
---
### Issues Editor(create issues , edit issues) Component 구현 현황
![Screenshot 2020-06-15 at 00 08 25](https://user-images.githubusercontent.com/49897409/84597107-7dfbb300-ae9c-11ea-81ce-81163d5283f7.jpg)

### Component 분류
- IssuesEditor : Issues에 관련된 전체적인 Layout을 잡아주는 역할 left : Issues 관련 정보 , Right : Label Milestone Picker (재사용 : create Issues , Edit Issues , Issues detail).
- MarkdownEditor : Markdown을 재사용 할 수 있도록 분류한 Component (onChange 등등 textarea에 update하는 eventHandler를 인자로 받는 로직을 추가할 예정) , ( create Issues , Edit Issues  , Issues detail(댓글 기능에 재사용 가능) )
- TimelineComment : User Profile Image를 인자로 받아서 말풍선 박스를 만들어 주는 Component (재사용 : 사용자가 create , Edit 할 때 또는 댓글이 여러개 달린 Issues에서 활용 예정)

 