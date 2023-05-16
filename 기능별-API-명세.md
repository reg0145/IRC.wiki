# 인증
- 서버 연결시 패스워드 입력
클라이언트 메시지:
```shell
PASS <password> // 서버에 접속할 때 요구되는 비밀번호를 입력합니다.
```
응답 코드:
- `001` : PASS 메시지가 성공적으로 처리되었음을 나타냅니다.
- `461` : 필수적인 매개변수가 누락되어 전송되었음을 나타냅니다. 이 경우, 클라이언트는 PASS 메시지를 다시 전송해야 합니다.
- `462` : 이미 인가가 성공된 클라이언트임을 나타냅니다.
- `464` : 필수적인 매개변수가 잘못 전송되었음을 나타냅니다. 이 경우, 클라이언트는 PASS 메시지를 다시 전송해야 합니다.

응답 메시지 :
- `461 "<client> <command> :Not enough parameters"`
- `462 "<client> :You may not reregister"`
- `464 "<client> :Password incorrect"`


# 사용자 닉네임 설정
클라이언트 메시지:
```shell
NICK <nickname> // 사용할 닉네임을 설정합니다.
```

응답 코드:
- `001`: 요청 성공
- `431`: `ERR_NONICKNAMEGIVEN `닉네임 매개변수가 없을 경우
- `432`: `ERR_ERRONEUSNICKNAME` 닉네임이 너무 길거나 형식이 잘못되었을 경우
- `433`: `ERR_NICKNAMEINUSE` 닉네임이 이미 사용 중일 경우
- `436`: `ERR_NICKCOLLISION` 다른 서버에 닉네임이 이미 사용 중일 경우

응답 메시지 :
- `001 <nickname> :Welcome to the IRC network mynickname!user@host`
- `431 :No nickname given`
- `433 <nickname> :Nickname is already in use.`
- `436 "<nick> :Nickname collision KILL`

# 사용자 이름 설정(사용자 등록)
클라이언트 메시지:
```
USER <username> <hostname> <servername> :<realname>
ex) USER guest tolmoon tolsun :Ronnie Reagan 
```

응답 코드:
- `001` : 요청 성공
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `462` : `ERR_ALREADYREGISTRED` 이미 등록된 사용자

응답 메시지 :
- `001 <nickname> :Welcome to the IRC network mynickname!user@host`
- `461 <command> :Not enough parameters`
- `462 :You may not reregister`

# 채널 참여 및 나가기
## JOIN
```
Command: JOIN
Parameters: <channel>{,<channel>} [<key>{,<key>}]

특정 채널 청취를 시작합니다. 
채널 가입 가능 여부는 *클라이언트가 연결된 서버에서만* 확인합니다. 
사용자가 채널에 가입하면, 채널에 영향을 미치는 모든 명령에 대한 알림을 수신합니다. (MODE, KICK, PART, QUIT, PRIVMSG/NOTICE)
JOIN 명령어는 *모든 서버에 broadcast 되어야* 합니다.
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
- `332` RPL_TOPIC : 채널 참여 성공시, 채널 주제가 있을 경우
- `331` RPL_NOTOPIC : 채널 참여 성공시, 채널 주제가 없을 경우
- `353` RPL_NAMREPLY : 채널 참여 성공시, 채널에 있는 사용자 목록(본인 포함)

응답메시지:
- `461 <command> :Not enough parameters`
- `473 <channel> :Cannot join channel (+i)`
- `474 <channel> :Cannot join channel (+b)`
- `475 <channel> :Cannot join channel (+k)`
- `471 <channel> :Cannot join channel (+l)`
- `403 <channel> :No such channel`
- `405 <channel> :You have joined too many channels`
- `:nick!nick@servername JOIN #channel`
- `332 <channel> :<topic>`
- `331 <channel> :No topic is set`
- `353 <channel> :[[@|+]<nick> [[@|+]<nick> [...]]]` : `@` 는 채널의 운영자, `+` 는 보이스 권한의 사용자를 나타냅니다.
## PART
```
Command: PART
Parameters: <channel>{,<channel>}

사용자가 보낸 채널의 활성 사용자 목록에서 제거되도록 합니다.
```
클라이언트 입력 예시:

```
PART #twilight_zone             // #twilight_zone 채널을 나감
PART #oz-ops,&group5            // &group5, #oz-ops 채널을 나감
```

응답 코드:

- `461` ERR_NEEDMOREPARAMS : 충분한 매개변수를 입력하지 않았을 때
- `442` ERR_NOTONCHANNEL : 멤버가 아닌 채널에 나가려 할 때
- `403` ERR_NOSUCHCHANNEL : 주어진 채널 이름이 유효하지 않을 때

응답메시지:
- `461 <command> :Not enough parameters`
- `442 <channel> :You're not on that channel`
- `403 <channel> :No such channel`
- `:nick!nick@servername JOIN #channel: [reason]`

# 메시지 보내기 및 받기
```
Command: PRIVMSG
Parameters: <receiver>{,<receiver>} <text to be sent>
```
- 메시지 예제
```
<Command Example>
PRIVMSG Angel :yes I'm receiving it !
; Angel에게 메시지 보내기

PRIVMSG %#bunny :Hi! I have a problem!
; Command to send a message to halfops and chanops on #bunny.

PRIVMSG @%#bunny :Hi! I have a problem!
; Command to send a message to halfops and chanops on #bunny. This command is
functionally identical to the above command.

<Message Example>
:Angel PRIVMSG Wiz :Hello are you receiving this message ?
; Message from Angel to Wiz.

:dan!~h@localhost PRIVMSG #coolpeople :Hi everyone!
; Message from dan to the channel #coolpeople
```
- 응답코드
  - ERR_NOSUCHNICK
    - `401 <nickname> :No such nick/channel`
  - ERR_NOSUCHSERVER
    - `402 <server name> :No such server`
  - ERR_CANNOTSENDTOCHAN
    - `404 <channel name> :Cannot send to channel`
  - ERR_TOOMANYTARGETS 
    - `407 <target> :Duplicate recipients. No message delivered`
  - ERR_NORECIPIENT 
    - `411 :No recipient given (<command>)`
  - ERR_NOTEXTTOSEND
    - `412 :No text to send`
  - ERR_NOTOPLEVEL
    - `413 <mask> :No toplevel domain specified`
  - ERR_WILDTOPLEVEL
    - `414 <mask> :Wildcard in toplevel domain`
  - RPL_AWAY
    - `301 <client> <nick> :<message>`
# 운영자 권한
```
네트워크에 운영 권한을 제공합니다.
```
클라이언트 메시지:

```cpp     
Command: OPER
Parameters: <name> <password>

ex) OPER admin admin
```
응답코드:
- `461` : `ERR_NEEDMOREPARAMS` 필요한 매개인자 수가 아닌 경우 
- `464` : `ERR_PASSWDMISMATCH` 비밀번호가 틀린 경우
- `381` : `RPL_YOUROPER` OPER 명령어에 성공적으로 연결이 된 경우, 권한을 받습니다.

응답 메시지:

- `461 <client> <command> :Not enough parameters`
- `464 <client> :Password incorrect`
- `381 <client> :You are now an IRC operator`

# 운영자 전용 명령
```
채널 운영자는 채널을 처음 생성한 사람으로 지정됩니다.
```

### KICK

클라이언트 메시지:

```cpp
KICK <channel> <kicked_user> [<comment>]

ex) KICK #channel kicked_user
```

- `<channel>`: 강제 퇴장시킬 채널의 이름
- `<user>`: 강제 퇴장시킬 사용자의 닉네임
- `<comment>`: 선택적으로 추가할 강제 퇴장 이유

응답 코드:
- `KICK <channel> <user>` : 강제 퇴장 성공시
- `403` : `ERR_NOSUCHCHANNEL` 주어진 채널 이름이 유효하지 않을 때
- `441` : `ERR_USERNOTINCHANNEL` 강퇴 대상자가 채널에 없는 경우
- `442` : `ERR_NOTONCHANNEL` 명령 사용자가 채널에 참여하지 않은 경우
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `476` : `ERR_BADCHANMASK` 
- `482` : `ERR_CHANOPRIVSNEEDED` 채널 운영자가 아닐 경우

응답 메시지 : 
- `KICK <channel> <kicked_user>` : 강제 퇴장 성공시, 모든 채널 사람들에게 전송
- `403 <channel> :No such channel`
- `441 <nick> <channel> :They aren't on that channel`
- `442 <channel> :You're not on that channel`
- `461 <command> :Not enough parameters`
- `476 : ?`
- `482 <channel> :You're not channel operator`


<br> 

### BAN

클라이언트 메시지:

```cpp
MODE <channel> +b <mask>

ex) MODE #channel +b ban_user
```

응답코드:
- `KICK <channel> <user>` : ban 성공시, kick과 응답 메시지가 동일하다.
- `403` : `ERR_NOSUCHCHANNEL ` 채널이 존재하지 않을 경우
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `482` : `ERR_CHANOPRIVSNEEDED` 채널 운영자가 아닐 경우

응답 메시지
- `KICK <channel> <kicked_user> : You are banned!`
- `461 <command> :Not enough parameters`
- `482 <channel> :You're not channel operator`

<br>

### ****TOPIC****

클라이언트 메시지:

```bash
TOPIC [channel] [<topic>]

ex) TOPIC #channel :Welcome to my channel!
```

- `<channel>`: 토픽을 변경하려는 채널 이름
- `[<topic>]`: 변경하려는 토픽, 파라미터가 없을 경우 현재 토픽을 반환

응답 코드:
- `331` : `RPL_NOTOPIC` 채널 주제가 없을 경우
- `332` : `RPL_TOPIC` 토픽 변경에 성공했을 경우
- `442` : `ERR_NOTONCHANNEL` 명령 사용자가 채널에 참여하지 않은 경우
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `482` : `ERR_CHANOPRIVSNEEDED` 채널 운영자가 아닐 경우

응답 메시지
- `331 <channel> :No topic is set`
- `332 <channel> :<topic>`
- `442 <channel> :You're not on that channel`
- `461 <command> :Not enough parameters`
- `482 <channel> :You're not channel operator`

<br>

### INVITE

클라이언트 메시지:

```bash
INVITE <nickname> <channel>

ex) invite invited_user #channel
```

- `<nickname>`: 초대하고자 하는 닉네임
- `<channel>`: 초대하고자 하는 채널

응답 코드:
- `341` : `RPL_INVITING` 사용자를 성공적으로 채널에 초대한 경우
- `401` : `ERR_NOSUCHNICK` 사용자가 존재하지 않을 경우
- `403` : `ERR_NOSUCHCHANNEL` 채널이 존재하지 않을 경우
- `442` : `ERR_NOTONCHANNEL` 명령 사용자가 채널에 참여하지 않은 경우
- `443` : 'ERR_USERONCHANNEL' 초대하고자 하는 사용자가 이미 채널에 있을 경우
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `482` : `ERR_CHANOPRIVSNEEDED` 채널 운영자가 아닌 경우

응답 메시지:
- `341 <channel> <nickname>`
- `401 <nickname> :No such nick/channel`
- `403 <channel name> :No such channel`
- `442 <channel> :You're not on that channel`
- `443 <user> <channel> :is already on channel`
- `461 <command> :Not enough parameters`
- `482 <channel> :You're not channel operator`

<br>

### MODE -i (invite only)

클라이언트 메시지:

```bash
MODE <channel> ±i 

ex) MODE #channel +i // 활성화
    MODE #channel -i // 비활성화
```

- `<channel>`: 설정 채널

응답 코드:
- `:<username>@<servername> MODE #채널 +i` 요청 성공
- `403` : `ERR_NOSUCHCHANNEL` 채널이 존재하지 않을 경우
- `442` : `ERR_NOTONCHANNEL` 채널에 참여되어 있지 않을 경우
- `461` : `ERR_NEEDMOREPARAMS` 파라미터가 충분하지 않을 경우
- `482` : `ERR_CHANOPRIVSNEEDED` 채널 운영자가 아닌 경우

응답 메시지:
- `:<username>@<servername> MODE #채널 +i`
- `403 <channel> :No such channel`
- `442 <channel> :You're not on that channel`
- `461 <command> :Not enough parameters`
- `482 <channel> :You're not channel operator`


## 참고
[rfc-editor](https://www.rfc-editor.org/rfc/rfc1459), 
[modern.ircdocs](https://modern.ircdocs.horse), 
[dd.ircdocs](https://dd.ircdocs.horse/refs), 
[IRC Numeric Replies](https://gist.github.com/proxypoke/2264878)
