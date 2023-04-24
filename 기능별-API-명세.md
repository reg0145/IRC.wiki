# 인증
- 서버 연결시 패스워드 입력
클라이언트 메시지:
```shell
PASS <password> // 서버에 접속할 때 요구되는 비밀번호를 입력합니다.
```
응답 코드:
- `001` : PASS 메시지가 성공적으로 처리되었음을 나타냅니다.
- `462` : 서버가 클라이언트의 메시지를 거부했음을 나타냅니다. 주로 인증 정보가 잘못되었거나, 클라이언트가 호스트 또는 IP 주소가 서버에서 허용되지 않았을 경우 발생합니다.
- `464` : 필수적인 매개변수가 누락되었거나 잘못된 형식으로 전송되었음을 나타냅니다. 이 경우, 클라이언트는 PASS 메시지를 다시 전송해야 합니다.

# 사용자 닉네임 설정
클라이언트 메시지:
```shell
NICK <nickname> // 사용할 닉네임을 설정합니다.
```

응답 코드:
- `001`: 연결이 성공적으로 이루어졌음을 나타냅니다.
- `431`: 사용자 이름이 설정되지 않았음을 나타냅니다.
- `432`: 닉네임이 너무 길거나 형식이 잘못되었음을 나타냅니다.
- `433`: 닉네임이 이미 사용 중이거나 잘못된 형식으로 설정되었음을 나타냅니다.
- `436`: 닉네임이 이미 사용 중이거나, 사용할 수 없는 닉네임임을 나타냅니다.

응답 메시지 :
- `001 mynickname :Welcome to the IRC network mynickname!user@host`
- `433 * newnickname :Nickname is already in use.`

# 사용자 이름 설정
# 채널 참여 및 나가기
클라이언트 메시지:

```
JOIN #<channel>       // #channel에 참여
JOIN &<channel> <key> // &channel에 key를 이용해 참여
JOIN #<channel>,&<channel> <key>           // #channel에 key를 이용해 참여, 
                                           // &channel에 key 없이 참여
JOIN #<channel1>,#<channel2> <key1>,<key2> // #channel1에 key1를 이용해 참여, 
                                           // #channel2에 key2를 이용해 참여
JOIN #<channel1>,#<channel2>               // #channel1, #channel2 참여
```

응답 코드:

- 461 : ERR_NEEDMOREPARAMS
- 474 : ERR_BANNEDFROMCHAN
- 473 : ERR_INVITEONLYCHAN
- 475 : ERR_BADCHANNELKEY
- 471 : ERR_CHANNELISFULL
- 476 : ERR_BADCHANMASK
- 403 : ERR_NOSUCHCHANNEL
- 405 : ERR_TOOMANYCHANNELS
- 332 : RPL_TOPIC

# 개인 메시지 보내기 및 받기

# 운영자 전용 명령

# Response
|code|name|description|reply|
|:--|:--|:--|:--|
|001|...|...|...|
|332|RPL_TOPIC|채널 주제를 결정하기 위해 TOPIC 메시지를 보낼 때 두 가지 응답 중 하나를 보냅니다. 주제가 설정되면 RPL_TOPIC이, 아니라면 RPL_NOTOPIC로 다시 전송됩니다.|`<channel> :<topic>`|
|403|ERR_NOSUCHCHANNEL|주어진 채널 이름이 유효하지 않음을 나타냅니다.|`<channel name> :No such channel`
|405|ERR_TOOMANYCHANNELS|허용된 최대 수의 채널에 가입한 사용자가 다른 채널에 가입하려고 할 때 사용자에게 전송됩니다.|`<channel name> :You have joined too many channels`|
|461|ERR_NEEDMOREPARAMS|충분한 매개변수를 제공하지 않았음을 알리기 위해 사용자에게 전송됩니다.|`<command> :Not enough parameters`|
|471|ERR_CHANNELISFULL|...|`<channel> :Cannot join channel (+l)`|
|473|ERR_INVITEONLYCHAN|...|`<channel> :Cannot join channel (+i)`|
|474|ERR_BANNEDFROMCHAN|...|`<channel> :Cannot join channel (+b)`|
|475|ERR_BADCHANNELKEY|...|`<channel> :Cannot join channel (+k)`|
|476|ERR_BADCHANMASK|...|...|


## 참고
[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc1459)
[IRC Numeric Replies](https://gist.github.com/proxypoke/2264878)
