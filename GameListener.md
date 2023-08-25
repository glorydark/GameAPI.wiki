## Register a listener for a game
以下是如何注册游戏房间监听器的方法，监听事件你可以在源码中的event部分看到。
GameListenerRegistry.registerEvents(gameName, new PvpGameListener(), this);

## Supported Events
### Block
* RoomBlockBreakEvent.java
* RoomBlockEvent.java
* RoomBlockPlaceEvent.java
* RoomBlockTreadEvent.java
### Entity
* RoomEntityDamageByEntityEvent.java
* RoomEntityEvent.java
* RoomProjectileHitEvent.java
* RoomProjectileLaunchEvent.java
### Player
* RoomPlayerChatEventjava
* RoomPlayerDeathEvent.java
* RoomPlayerDropltemEvent.java
* RoomPlayerEvent.java
* RoomPlayerInteractEvent.java
* RoomPlayerltemConsumeEvent,java
* RoomPlayerltemHeldEvent,java
* RoomPlayerJoinEventjava
* RoomPlayerJumpEvent.java
* RoomPlayerLeaveEvent.java
* RoomPlayerMoveEvent.java
* RoomPlayerPreJoinEventjava
* RoomPlayerRespawnEvent.java
* RoomPlayerToggleGlideEvent.java
* RoomPlayerToggleSneakEvent.java
* RoomPlayerToggleSprintEventjava
* RoomSpectatorJoinEvent.java
* RoomSpectatorLeaveEvent.java
### Room
RoomCeremonyEvent.java
RoomEndEvent,java
RoomGameEndEvent.java
RoomGameStartEvent.java
RoomNextRoundPreStartEvent.java
RoomPreStartEvent.java
RoomReadyStartEvent.java
