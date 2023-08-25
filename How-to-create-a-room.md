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
    /**
     * This method is to load a room, either temporary or normal.
     *
     * @param map mapName
     * @return room
     */
    public Room loadRoom(String map){
        RoomRule roomRule = new RoomRule(0);
        roomRule.setAllowDamagePlayer(true);
        roomRule.setNoTimeLimit(true);
        Room room = new Room("PvpGame", roomRule, "", 1);
        room.setTemporary(true);
        Map<String, Object> config = (Map<String, Object>) mapConfigs.getOrDefault(map, new HashMap<>());
        if (config.containsKey("LoadWorld")) {
            String backup = (String) config.get("LoadWorld");
            room.setRoomLevelBackup(backup);
            String newName = room.getGameName() + "_" + backup + "_" + UUID.randomUUID();
            room.setRoomName(newName);
            if (Arena.copyWorldAndLoad(newName, backup)) {
                room.setPlayLevel(Server.getInstance().getLevelByName(newName));
                if (Server.getInstance().isLevelLoaded(newName)) {
                    Server.getInstance().getLevelByName(newName).setAutoSave(false);
                    this.getLogger().info("Room 【" + backup + "】 loaded！");

                    if(config.containsKey("WaitSpawn")){
                        room.setWaitSpawn(((String) config.get("WaitSpawn")).replace(backup, newName));
                    }else{
                        this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in WaitSpawn Configuration!");
                        return null;
                    }

                    if(config.containsKey("StartSpawn")){
                        room.addStartSpawn(((String) config.get("StartSpawn")).replace(backup, newName));
                    }else{
                        this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in StartSpawn Configuration!");
                        return null;
                    }

                    if(config.containsKey("WaitTime")){
                        room.setWaitTime((int) config.get("WaitTime"));
                    }else{
                        this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in WaitTime Configuration!");
                        return null;
                    }

                    if(config.containsKey("GameTime")){
                        room.setGameTime((int) config.get("GameTime"));
                    }else{
                        this.getLogger().error("Failed to load the room "+map+", caused by the wrong format in GameTime Configuration!");
                        return null;
                    }
                    room.setMinPlayer(2);
                    room.setMaxPlayer(2);
                    room.setEndSpawn(Server.getInstance().getDefaultLevel().getSpawnLocation().getLocation());
                    room.setWinConsoleCommands((List<String>) config.getOrDefault("WinCommands", new ArrayList<>()));
                    room.setLoseConsoleCommands((List<String>) config.getOrDefault("FailedCommands", new ArrayList<>()));

                    GameAPI.loadRoom(room, RoomStatus.ROOM_STATUS_WAIT);
                    this.getLogger().info("Room "+map+" loaded successfully!");
                    return room;
                } else {
                    this.getLogger().error("Failed to load the map: " + backup);
                }
            } else {
                this.getLogger().error("Failed to copy the map!");
            }
        } else {
            this.getLogger().error("Failed to load the room, caused by: MapNotFoundException");
        }
        return null;
    }
}
```