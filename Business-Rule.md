# :file_folder: Bridge-SNS의 Business Logic

## :memo: User
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: Bridge SNS를 이용하기 위해서는 `회원가입`을 해야한다.  
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자가 업로드하는 하나의 글은 `Post`이며, 사용자가 업로드한 글이 모여있는 사용자 페이지를 `Feed`라 칭한다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자는 `메인 페이지`에서 자신과 자신이 팔로우한 사람들의 게시물만 볼 수 있다.   


## :memo: Post
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자는 포스트를 생성할 때 사진을 `최소 1개부터 최대 5개`까지 첨부할 수 있다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자는 포스트를 수정할 때 사진은 수정할 수 없고 글만 수정할 수 있다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자는 포스트에 댓글을 달 수 있다.   


## :memo: Follow
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 팔로우는 사용자가 다른 사용자의 포스트를 `구독`하는 것이다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 언팔로우는 사용자가 다른 사용자의 포스트를 `구독 취소`하는 것이다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 팔로잉은 다른 사용자가 사용자의 포스트를 구독하는 것이다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 팔로워는 사용자를 팔로잉하는 사람을 지칭한다.   


## :memo: Like
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: `좋아요`는 어떠한 포스트를 사용자가 그의 팔로워들과 공유하는 것이다.


## :memo: Alarm
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자가 다른 사용자를 팔로우하면 해당 사용자에게 알림이 간다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자가 포스트를 업로드하면 해당 사용자의 팔로워들에게 알림이 간다.   

