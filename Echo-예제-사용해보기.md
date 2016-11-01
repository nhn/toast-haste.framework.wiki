# Echo 예제
- Haste framework를 사용해서 간단한 Echo 서버를 개발해보면서, 기본적인 사용법을 알아본다.
- Echo 클라이언트 예제는 아래 리파지토리의 위키에서 볼 수 있습니다.
    - [Haste SDK for .NET](https://github.com/nhnent/haste.sdk.net)

# Echo 서버
- Haste framework를 체크아웃 받으면, `com.nhnent.haste.example.echoserver` 패키지의 `EchoServer` 클래스의 `main` 함수를 통해서 Echo 서버를 실행할 수 있습니다.

### 1. `GameServerBootstrap`을 통한 서버 설정
```java
public class EchoServer {
    private static final int PORT = 5056;

    public static void main(String[] args) {
        GameServerBootstrap bootstrap = new GameServerBootstrap();

        bootstrap.application(new EchoServerApplication())
                .option(UDPOption.THREAD_COUNT, 2)
                .option(UDPOption.SO_RCVBUF, 1024)
                .option(UDPOption.SO_SNDBUF, 1024)
                .bind(PORT).start();
    }
}
```
### 2. `EchoServerApplication` 에서 `ClientPeer`를 생성하는 코드를 추가합니다. 
- `ClientPeer`는 클라이언트가 접속할 때 생성되는 Peer 객체입니다.
```java
public class EchoServerApplication extends ServerApplication {
    @Override
    protected void setup() {
    }

    @Override
    protected void tearDown() {
    }

    @Override
    protected ClientPeer createPeer(InitialRequest initialRequest, NetworkPeer networkPeer) {
        return new EchoPeer(initialRequest, networkPeer);
    }
}
```
### 3. 실제 주고받는 데이터인 `EchoMessage` 클래스를 구현합니다. 
- 데이터는 `MessageBridge`를 상속받아서 구현하면 `FieldParameter` 어노테이션을 이용해서 쉽게 구현할 수 있습니다.
```java
public class EchoMessage extends MessageBridge {
    public static final short MESSAGE = 0;

    public EchoMessage(RequestMessage request) {
        super(request);
    }

    @FieldParameter(Code = MESSAGE)
    public String message;
}
```
### 4. 실제 클라이언트와 데이터 송수신을 하는 `EchoPeer` 클래스를 구현합니다.
```java
public class EchoPeer extends ClientPeer {
    private static final Logger logger = LoggerFactory.getLogger(EchoPeer.class);

    public EchoPeer(InitialRequest initialRequest, NetworkPeer networkPeer) {
        super(initialRequest, networkPeer);
    }

    @Override
    protected void onReceive(RequestMessage request, SendOptions options) {
        EchoMessage message = new EchoMessage(request);

        logger.info(MessageFormat.format("Client message is \"{0}\"", message.message));

        ResponseMessage response = message.toResponse();
        this.send(response, options);
    }

    @Override
    protected void onDisconnect(DisconnectReason reason, String detail) {
    }
}
```