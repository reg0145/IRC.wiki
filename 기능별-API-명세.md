### 인증

- `NICK <nickname>`: 사용할 닉네임을 설정합니다.
  예시:

  ```
  NICK mynickname
  ```
- `USER <username> <hostname> <servername> :<realname>`: 사용자 정보를 설정합니다.
  예시:

  ```
  USER myusername myhostname myservername :myrealname
  ```
- `PRIVMSG NickServ :IDENTIFY <password>`: NickServ에게 사용자를 인증합니다.
  예시:

  ```
  PRIVMSG NickServ :IDENTIFY mypassword
  ```
### 사용자 닉네임 설정, 사용자 이름 설정

- `NICK <nickname>`: 사용할 닉네임을 설정합니다.
  예시:

  ```
  NICK mynickname
  ```
- `USER <username> <hostname> <servername> :<realname>`: 사용자 정보를 설정합니다.
  예시:

  ```
  USER myusername myhostname myservername :myrealname
  ```

### 채널 참여
- `JOIN <channel>`: 지정한 채널에 참여합니다.
  예시:

  ```
  JOIN #mychannel
  ```

### 개인 메시지 보내기 및 받기
- `PRIVMSG <nickname/channel> :<message>`: 지정한 대상에게 개인 메시지를 보냅니다.
  예시:

  ```
  PRIVMSG myfriend :Hello! How are you?
  ```
- 개인 메시지를 받을 때, 대상의 닉네임이 표시됩니다.

### 운영자 전용 명령
- `MODE <channel> <mode>`: 채널 모드를 설정합니다. 운영자 권한이 필요한 명령어입니다.
  예시:

  ```
  MODE #mychannel +o myfriend
  ```
- `KICK <channel> <nickname> <reason>`: 지정한 사용자를 채널에서 추방합니다. 운영자 권한이 필요한 명령어입니다.
  예시:

  ```
  KICK #mychannel myfriend Spamming
  ```


예제)

클라이언트 메시지:
```c
NICK <nickname> // 사용할 닉네임을 설정합니다.
```

응답 메시지:
- `001`: 연결이 성공적으로 이루어졌음을 나타냅니다.
- `431`: 사용자 이름이 설정되지 않았음을 나타냅니다.
- `432`: 닉네임이 너무 길거나 형식이 잘못되었음을 나타냅니다.
- `433`: 닉네임이 이미 사용 중이거나 잘못된 형식으로 설정되었음을 나타냅니다.
- `436`: 닉네임이 이미 사용 중이거나, 사용할 수 없는 닉네임임을 나타냅니다.