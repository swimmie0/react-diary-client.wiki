![initial schema](https://user-images.githubusercontent.com/37537202/119270109-0bf82600-bc36-11eb-91bf-a737b74d1283.png)

# 사용자 user 
- id : 사용자 식별자
- name : 사용자 이름
- email: 사용자 이메일 
- blogTitle : 블로그 제목

# 다이어리 게시글 post
- id : 글 식별자
- userId : 사용자 아이디
- content : 글 내용
- createdAt : 제출 시각
- moodId : 감정 테마 식별자
- isCompleted : 최종제출 여부 (임시저장 기능용 미정)

# 감정 테마 mood 
- id: 테마 식별자
- type: 테마 내용 ('happy', 'soso', 'sad')

