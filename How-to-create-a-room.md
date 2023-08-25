## Introduction
```
Room
- RoomRule
- Basic Parameters(e.g. wait time, ceremony time, ...)
```
### RoomRule
``` java
boolean allowBreakBlock=true
boolean allowPlaceBlock=true
int gameMode // public RoomRule(Integer gameMode) { this.gameMode = gameMode; }
boolean allowReadyStartWalk=true
boolean allowDropItem=true
List<String> allowBreakBlocks=new ArrayList<>()
List<String> allowPlaceBlocks=new ArrayList<>()
boolean allowDamagePlayer=true
boolean allowExplosion=true
boolean allowEntityExplosionDamage=true
boolean allowBlockExplosionDamage=true
boolean allowExplosionBreakBlock=true
boolean allowMagicDamage=true
boolean allowFireDamage=true
boolean allowHungerDamage=true
boolean allowDrowningDamage=true
boolean allowLightningDamage=true
boolean allowFallDamage=true
boolean allowProjectTileDamage=true
boolean allowSuffocationDamage=true
float defaultHealth=20
boolean allowFoodLevelChange=true
boolean allowRespawn=true
boolean allowCraft=true
int respawnCoolDownTick=20
int spectatorGameMode=3
boolean needPreStartPass=false
boolean personal=false
boolean noTimeLimit=false
boolean allowSpectators=true
boolean allowAttackCoolDown=false
boolean experimentalFeature=false
List<String> allowJoinPlayers=new ArrayList<>()
``` 

## Example
This example can be used in many scenerios with few tweaks.
```java
public Room loadRoom(String map) {
	// 设置房间规则
	RoomRule roomRule = new RoomRule(0);
	roomRule.setAllowDamagePlayer(true);
	roomRule.setNoTimeLimit(true);
	// 创建房间变量，playLevel设为null是为了方便下面进行设置
	Room room = new Room("PvpGame", roomRule, null, "", 1);
	// 设置房间为临时房间，这样房间就不会自动加载地图备份了
	room.setTemporary(true);
	Map<String, Object> config = (Map<String, Object>) mapConfigs.getOrDefault(map, new HashMap<>());
	if (config.containsKey("LoadWorld")) {
		String backup = (String) config.get("LoadWorld");
		// 设置房间备份地图，此地图应该放在GameAPI/worlds下
		// room.setRoomLevelBackup(backup);
		// 此处无需设置，因为这个房间是临时房间
		String newName = room.getGameName() + "_" + backup + "_" + UUID.randomUUID();
		// 设置房间名
		room.setRoomName(newName);
		// 从备份处加载地图，此地图应该放在GameAPI/worlds下
		if (WorldTools.loadLevelFromBackUp(newName, backup)) {
			// 设置游戏世界（必须设置）
			room.setPlayLevel(Server.getInstance().getLevelByName(newName));
			this.getLogger().info("Room 【" + backup + "】 loaded！");

			// 下面是加载出生点配置，这些配置如果出错则会报错，返回null值。
			if(config.containsKey("WaitSpawn")) {
				room.setWaitSpawn(((String) config.get("WaitSpawn")).replace(backup, newName));
			} else {
				this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in WaitSpawn Configuration!");
				return null;
			}

			if(config.containsKey("StartSpawn")) {
				room.addStartSpawn(((String) config.get("StartSpawn")).replace(backup, newName));
			} else {
				this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in StartSpawn Configuration!");
				return null;
			}

			// 下面是加载等待时间、游戏最大时间，这些配置如果出错则会报错，返回null值。
			if(config.containsKey("WaitTime")) {
				room.setWaitTime((int) config.get("WaitTime"));
			} else {
				this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in WaitTime Configuration!");
				return null;
			}

			if(config.containsKey("GameTime")) {
				room.setGameTime((int) config.get("GameTime"));
			} else {
				this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in GameTime Configuration!");
				return null;
			}

			// 设置房间最大最小人数
			room.setMinPlayer(2);
			room.setMaxPlayer(2);

			// 设置默认返回地点为服务器默认出生点
			room.setEndSpawn(Server.getInstance().getDefaultLevel().getSpawnLocation().getLocation());

			// 设置胜利、失败指令，自带%player%变量
			room.setWinConsoleCommands((List<String>) config.getOrDefault("WinCommands", new ArrayList<>()));
			room.setLoseConsoleCommands((List<String>) config.getOrDefault("FailedCommands", new ArrayList<>()));

			// 加载房间，到此处房间加载正式完成！
			GameAPI.loadRoom(room, RoomStatus.ROOM_STATUS_WAIT);
			this.getLogger().info("Room "+map+" loaded successfully!");
			return room;
		} else {
			this.getLogger().error("Failed to copy the map!");
		}
	} else {
		this.getLogger().error("Failed to load the room, caused by: MapNotFoundException");
	}
	return null;
}
```