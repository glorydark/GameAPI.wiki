Welcome to the GameAPI wiki!

## Introduction

GameAPI is a depend that allows developers to write a mini-game plugin with ease. Given that some developers are interested in this depend, I, despite the fact that this plugin is personally used, will give you a brief introduction about how to use it in a common way.

**Note: Advice for this plugin will be mostly ignored, because this is privately used!**

## Difference between nkx plugins and GameAPI plugins

Writing a plugin with GameAPI is much more similar with writing a nkx plugin. Here is a basic structure of GameAPI: 

* Plugin
  * Listener
  * Command
  * Others

Speaking of these sections, only Listener is changed to GameListener. You can use GameListenerRegistry to register a listener!

## Useful tools & extensions

In this plugin, a variety of tools is to behold. You can easily give a effect by reading from a map. Also, with few steps, you can add some effects for players standing on a specific block. You can even use RoomItem to easily add some props both in game or before game.

## Others
It is not hard to make a room, because the steps to make one is always nearly identical in most steps. You can find the frequent methods in GameAPI-Example.