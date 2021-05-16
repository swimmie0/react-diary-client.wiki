![initial schema](https://user-images.githubusercontent.com/37537202/118406405-ea87bf00-b6b6-11eb-8f30-be197d5ba9bd.png)



## user
- id
- name : 사용자 이름
- blogTitle : 블로그 제목

## post
- id
- userId : 사용자 아이디
- title : 글 제목
- content : 글 내용
- isBookmarked : 책갈피 여부
- isCompleted : 최종제출 여부 (임시저장 기능용)
- createdAt : 제출 시각