Welcome to the ProjectileSystem wiki!

# How to  run example project .

 1.  Buy plugins "Table Projectile System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "ProjectileSystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "ProjectileSystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/b4c8cc9b-263c-4537-93a1-a0a609594dd8)

# How to add one projectile.

1. Add projectile actor.

![image](https://github.com/user-attachments/assets/08020728-4ae6-4d0d-a0eb-8c7d4d1dbab3)

2. Add one projectile AnimMontage. 

![image](https://github.com/user-attachments/assets/18f8c794-5b4f-44cd-9b37-9a6f2e4b1899)

Run Section: move and projectile hit event, 
End Section: destroy actor

3. Find DT_ProjectilePrototype, add projectile config 

![image](https://github.com/user-attachments/assets/6eb20f7a-8040-4df7-aaf3-a0113222c3f4)

Motion Type : Straight / Follow
Lifetime: destroy time.
...

4. Anim Montage add create projectile event.  

![image](https://github.com/user-attachments/assets/f57c1ec5-1a0b-41df-93f0-550d767173ba)

# Blueprint Description

* Assets: Character,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage,Projectile
* Config: Character,Projectile
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/rPYAbGIxVII)