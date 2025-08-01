# Introduction

This repository serves as a primer for information needed to start and run a **BF4 server**.

---

## Hosting Game Servers

Due to the **closed-source nature** of BF4 game servers, they **must be rented through EA-affiliated partners**. Self-hosting a game server is **not officially supported**. While server files may exist unofficially "in the wild," running them would be outside of official channels.

---

## How Do Custom Servers Work?

### Server Configuration

BF4 game servers offer out-of-the-box configuration settings for common properties like **map rotation** and **player count**. Your hosting provider will supply a mechanism for configuration, usually a way to edit a text file with your desired settings.

### Server Commands

**Built-in server commands** allow you to trigger actions, such as changing a map or moving a player.

### Remote Control

BF4 game servers support a protocol called **RCON** (Remote Console), which enables sending and receiving data and commands from the server. Various **open-source applications** utilize this protocol. The most popular is a Windows desktop application called **Procon**.

### Advanced Logic/Customization

**Advanced server administration** and **custom capabilities** are implemented through the Procon application and its plugins. Procon and its plugins read data from the server (e.g., player, loadout, event information) and apply custom logic to determine when and what server commands to issue. This means while many features are possible (like enforcing bans or chat monitoring), all custom functionalities rely on the fundamental building blocks of game server commands, configuration, and RCON. Naturally, total capability is limited without the ability to directly update the game server itself.

### Server commands
There are built in server commands to trigger actions. Ex. change map, move a player, etc

### Remote control
BF4 game servers support a protocol called RCON(Remote CONsole) which allows sending/receiving data and commands from the game server.
Various applications using this protocol are opensource and publicly available.
The most popular/commonly used one is a desktop app for Windows called Procon. 

### Advanced logic/customization

Advanced server admin/custom capability are implemented as part of the Procon application and various plugins that run on top of it.
Procon and its plugins will read data from the server such as player/loadout/event information. 
It will apply custom logic to decide when/what kind of server commands to issue.
This means that while many things are possible such as enforcing bans/chat monitoring etc. 
All custom features rely on the building blocks of the game server commands/configuration/RCON and naturally total capability will be limited without ability to update the game server itself. 