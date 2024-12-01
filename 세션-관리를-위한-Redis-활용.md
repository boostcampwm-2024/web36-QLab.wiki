# 세션 관리를 위한 Redis 활용
로그인이 없는 서비스이기 때문에 세션으로 사용자를 관리하였습니다.

Redis를 저장소로 활용하여 세션을 관리하도록 하였고, ioredis를 통해 NestJS에서 Redis를 사용하였습니다.

<br>

## 만료된 세션 관리 PubSub & keyspace notification

세션을 Redis에 만료시간을 기록하여 저장하였습니다. 그리고 만료되어서 Redis에서 제거되는 경우, 쿼리 실행환경과 연결되어 있는 DB의 정보들과 연결을 제거해야하였습니다.

따라서 Redis에 이벤트를 등록하고, 이벤트가 발생하면 그에 따라서 서비스로직이 실행되도록 구현하였습니다.

<br>

### keyspace notification

아래와 같이 두가지 옵션을 활성화하여 이벤트를 등록하였습니다.

- E : Key 이벤트 활성화 옵션
- x : 키의 만료 이벤트 활성화 옵션

```jsx
this.defaultConnection.on('ready', () => {
  this.defaultConnection.config('SET', 'notify-keyspace-events', 'Ex');
});
```
<br>

### PubSub

```tsx
private subscribeToExpiredEvents() {
  this.pubsub.subscribe('__keyevent@0__:expired');

  this.pubsub.on('message', (event, session) => {
    this.queryDBAdapter.dropDatabase(session);
  });
}
```

- **subscribe(channel)** : 채널(이벤트) 구독
    - `__keyevent@0__:expired` : Redis에서 특정 키가 만료될 때 발생하는 이벤트를 발생시키는 특수 채널
    
    사용자의 세션이 만료된 시점에 데이터베이스를 제거하는 로직을 실행시켜야 하였기 때문에,  `__keyevent@0__:expired` 채널을 구독하였습니다.
    
- **on(channel, message)**
    - `__keyevent@0__:expired` 채널에서는 만료된 키 값을 message로 반환합니다.
    
    key값을 세션ID로 설정하여 관리하고 있었으므로, 두번째 인자로 전달받은 message를 인자로 전달하여 그에 따른 서비스 로직 함수로 전달하였습니다.
    
