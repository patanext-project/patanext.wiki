# Contributing

## Requirements
- (Optional) An IDE for coding in C# (VS Code, Visual Studio, Jetbrains Rider, …)
- .NET 5 SDK (Download Link)
- Latest Unity Beta for the client (https://unity3d.com/unity/beta/2021.2.0b6)
- git (this tutorial will use https://cli.github.com/ and https://git-scm.com/downloads )
- At least 1-2GB of free storage
- A github account (https://github.com)

## Setting Up `github-cli`
First, open the command line, and execute `gh auth login`  
I personally used these settings to connect  
![Opt1 Github.com, Opt2 HTTPS, Opt3 Yes, Opt4 Login with a web browser](https://media.discordapp.net/attachments/600345399097819179/874233008507478016/Ynut0teClNl8y1B9P09VgB8i3RK-CKObDr5JSI2njaRJbV8sS7VMHAHFGRid4HzHX5jqiNHpLUeY1Rpp0R4sU-qlE4h824D2nwQ1.png)

## Cloning the project
_Acknowledgement: This guide was made for the intention of modifying only the game.  
If you want to modify parts such as the framework then this guide wasn’t made for that._

Now, in an empty folder, open the command line and execute these commands:
```
gh repo clone patanext-project/patanext Game.PataNext
gh repo clone patanext-project/patanext.masterserver MasterServer.PataNext
gh repo clone StormiumTeam/GameHost.Simulation.Networking Module.Networking
gh repo clone guerro323/GameHost FrameWork.GameHost
```

If you wish to have the client (may be necessary if the current public client isn't up to date)
```
gh repo clone StormiumTeam/package.stormiumteam.shared Common/Packages/package.stormiumteam.shared
gh repo clone StormiumTeam/package.stormiumteam.gamebase Common/Packages/package.stormiumteam.gamebase
gh repo clone patanext-project/package.patapon.core Common/Packages/package.patapon.core
gh repo clone patanext-project/patanext.client.unity Clients/Patapon/UnityClient
```

Once done, you’ll have these folders:
- Common
- Clients
- FrameWork.GameHost
- Game.PataNext
- MasterServer.PataNext
- Module.Networking

## Getting updates
Open the command line, and go to each to execute this command  
`git pull`

## Updating your repository
Updating your repository is crucial on each you make for historial purposes.
When you think you did a good step in what you implemented, run this command:
```
git commit -m ”My Commit Description (add what you changed principaly, it must be short)”
```