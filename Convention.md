## Commit Convention
커밋 메시지 첫 줄 컨벤션은 다음과 같다.  
`{:이모지:} 커밋 메시지 (#{issue number})` 의 형태이며 이모지와 커밋메시지 사이, 그리고 커밋메시지와 이슈넘버의 여는 괄호 사이에 space가 있음에 유의한다.
  
#### 예시  
:sparkles: 수정 버튼 만들기 (#1)

</br></br>

## Commit Tag

|아이콘|유형|설명|
|:--:|:--:|:--:|
|:sparkles:|새 기능|New feature or request|
|:memo:|문서 추가/수정|Improvements or additions to documentation|
|:recycle:|코드 리팩토링|Refactor code.|
|:bug:|버그|Something isn't working|

</br></br>

## 브랜치 룰    
Branch Type    
main : 배포 가능한 상태의 브랜치   
dev : 개발 과정 중 하나의 feature/bug를 완료하고 merge하는 브랜치   
feat : 하나의 기능을 구현하는 브랜치   
hotfix : main에서 긴급한 수정사항이 생겼을 때 수정하는 브랜치   
bugfix : 개발 과정 중 발생한 버그를 수정하는 브랜치   

</br></br>

## Naming method  
branch 양식 {옵션}/{브랜치 명} (소문자, kebab-case) 

ex) feat/option-selection  