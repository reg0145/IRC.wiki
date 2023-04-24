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

응답 메시지 :
- `462 ":You may not reregister"`
- `464 ":Password incorrect"`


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
```
Command: JOIN
Parameters: <channel>{,<channel>} [<key>{,<key>}]
```
클라이언트 입력 예시:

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

- `461` ERR_NEEDMOREPARAMS : 충분한 매개변수를 입력하지 않았을 때
- `473` ERR_INVITEONLYCHAN : 초대 없이 초대만으로 참여 가능한 채널에 참여하려 했을 때
- `474` ERR_BANNEDFROMCHAN : 차단된 채널에 참여하려 했을 때
- `475` ERR_BADCHANNELKEY : 키가 없거나 잘못된 키를 통해 키로 잠금된 채널에 참여하려 했을 때
- `471` ERR_CHANNELISFULL : `+l` 로 설정되고 이미 가득 찬 채널에 참여하려 했을 때
- `476` ERR_BADCHANMASK : 지정된 마스크 채널이 잘못되었을 때
- `403` ERR_NOSUCHCHANNEL : 주어진 채널 이름이 유효하지 않을 때
- `405` ERR_TOOMANYCHANNELS : 허용된 최대 수의 채널에 가입한 사용자가 다른 채널에 가입하려고 할 때
- `332` RPL_TOPIC : 채널 주제를 결정하기 위해 TOPIC 메시지를 보낼 때 두 가지 응답 중 하나를 보냅니다. 주제가 설정되면 RPL_TOPIC이, 아니라면 RPL_NOTOPIC로 다시 전송됩니다.
- `331` RPL_NOTOPIC

응답메시지:

- `461` : `"<command> :Not enough parameters"`
- `473` : `"<channel> :Cannot join channel (+i)"`
- `474` : `"<channel> :Cannot join channel (+b)"`
- `475` : `"<channel> :Cannot join channel (+k)"`
- `471` : `"<channel> :Cannot join channel (+l)"`
- `403` : `"<channel name> :No such channel"`
- `405` : `"<channel name> :You have joined too many channels"`
- `332` : `"<channel> :<topic>"`
- `331` : `"<channel> :No topic is set"`

# 메시지 보내기 및 받기
```
Command: PRIVMSG
Parameters: <receiver>{,<receiver>} <text to be sent>
```
- 메시지 예제
```
PRIVMSG Angel :yes I'm receiving it !
; Command to send a message to Angel.

PRIVMSG %#bunny :Hi! I have a problem!
; Command to send a message to halfops and chanops on #bunny.

PRIVMSG @%#bunny :Hi! I have a problem!
; Command to send a message to halfops and chanops on #bunny. This command is
functionally identical to the above command.

:Angel PRIVMSG Wiz :Hello are you receiving this message ?
; Message from Angel to Wiz.

PRIVMSG jto@tolsun.oulu.fi :Hello !
; Message to a client on server

PRIVMSG $*.fi :Server tolsun.oulu.fi rebooting.
; Message to everyone on a server which has a name matching *.fi.

PRIVMSG #*.edu :NSFNet is undergoing work, expect interruptions
; Message to all users who come from a host which has a name matching *.edu.
```
- 응답코드
  - [ERR_NOSUCHNICK](https://modern.ircdocs.horse/#errnosuchnick-401) (401)
  - [ERR_NOSUCHSERVER](https://modern.ircdocs.horse/#errnosuchserver-402) (402)
  - [ERR_CANNOTSENDTOCHAN](https://modern.ircdocs.horse/#errcannotsendtochan-404) (404)
  - ERR_TOOMANYTARGETS (407)
  - [ERR_NORECIPIENT](https://modern.ircdocs.horse/#errnorecipient-411) (411)
  - [ERR_NOTEXTTOSEND](https://modern.ircdocs.horse/#errnotexttosend-412) (412)
  - ERR_NOTOPLEVEL (413)
  - ERR_WILDTOPLEVEL (414)
  - [RPL_AWAY](https://modern.ircdocs.horse/#rplaway-301) (301)

# 운영자 전용 명령
```
채널 운영자는 채널을 처음 생성한 사람으로 지정됩니다.
```

### KICK

클라이언트 메시지:

```cpp
KICK <channel> <user> [<comment>]

ex) KICK #mychannel myuser
```

- `<channel>`: 강제 퇴장시킬 채널의 이름
- `<user>`: 강제 퇴장시킬 사용자의 닉네임
- `<comment>`: 선택적으로 추가할 강제 퇴장 이유

응답 코드:

- `404`: 사용자가 강제 퇴장시키려는 채널에 참여하지 않은 경우
- `441`: 사용자가 강제 퇴장시키려는 사용자가 채널에 없는 경우
- `482`: 사용자가 강제 퇴장시키려는 사용자가 채널 운영자 권한을 가지고 있지 않은 경우

응답 메시지 : 

- `404 your_nick #channel` : 강제 퇴장시키려는 채널에 참여하지 않은 경우
- `441 your_nick #channel` : 강제 퇴장시키려는 사용자가 채널에 없는 경우
- `482 your_nick #channel` : 사용자가 강제 퇴장시키려는 사용자가 채널 운영자 권한을 가지고 있지 않은 경우
- `KICK #channel kicked_user` : 강제 퇴장 성공시, 모든 채널 사람들에게 전송

<br> 

### BAN

클라이언트 메시지:

```cpp
MODE #channel +b mask

ex) MODE #mychannel +b user123
```

응답코드:

- `324`: 사용자 차단에 성공했을 경우
- `472`: 사용자 차단에 실패했을 경우

응답 메시지

- `324 your_nick #mychannel +b user123` : 사용자 차단 성공
- `472 your_nick #mychannel` : 사용자 차단 실패

<br>

### ****TOPIC****

클라이언트 메시지:

```bash
TOPIC [channel] [<topic>]

ex) TOPIC #mychannel :Welcome to my channel!
```

- `<channel>`: 토픽을 변경하려는 채널 이름
- `[<topic>]`: 선택적 매개변수로, 설정하려는 새로운 토픽입니다. 이 매개변수가 제공되지 않으면 채널의 현재 토픽을 가져옵니다.

응답 코드:

- `332` : 토픽 변경에 성공했을 경우
- `482` : 토픽 변경에 실패했을 경우, 운영자가 아닐 경우

응답 메시지

- `332 your_nick #mychannel :Welcome to my channel!`  : 토픽 변경 성공 (“Welcome to my cannel!”)
- `482 your_nick #mychannel :You're not channel operator` : 토픽 변경 실패 (운영자가 아닐 경우)

<br>

### invite

클라이언트 메시지:

```bash
INVITE <nickname> <channel>

ex) invite user123 #example
```

- `<nickname>`: 초대하고자 하는 닉네임
- `<channel>`: 초대하고자 하는 채널

응답 코드:

- `341` : 사용자를 성공적으로 채널에 초대한 경우
- `401` : 사용자가 존재하지 않을 경우
- `403` : 존재하지 않는 채널을 지정하여 초대를 시도한 경우
- `482` : 채널 운영자나 채널 오퍼레이터가 아닌 사용자가 초대 메시지를 보내려고 시도한 경우

응답 메시지:

- `341 <nickname> <your_nick> :has been invited to <channel>` : 초대 성공했을 경우, 초대한 사용자, 초대된 사용자에게 둘에게 메시지를 보낸다.

## 참고
[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc1459)
[IRC Numeric Replies](https://gist.github.com/proxypoke/2264878)
