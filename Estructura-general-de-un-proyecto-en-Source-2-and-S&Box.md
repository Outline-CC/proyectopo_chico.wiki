```
project_root/
├─ code/
│  ├─ chat/
│  │  ├─ *.razor
│  │  ├─ *.scss
│  ├─ ui/
│  │  ├─ menu.razor
│  │  ├─ menu.scss
│  │  ├─ etc....
│  ├─ player.cs
│  ├─ etc.cs
├─ maps/
│  ├─ prefabs/
│  │  ├─ lamp.vmap
│  ├─ mymap.vmap
├─ materials/
│  ├─ ice/
│  │  ├─ assets/
│  │  │  ├─ textures/
│  │  │  │  ├─ etc.jpg
│  │  │  │  ├─ mat_albedo.jpg/tga/png/etc
│  │  │  │  ├─ mat_normal.jpg
│  │  ├─ broken_ice.vmat
├─ models/
│  ├─ oso/
│  │  ├─ assets/
│  │  │  ├─ models/
│  │  │  │  ├─ oso_escala_original.fbx/dmx/idk (dont remember)
│  │  │  │  ├─ oso_escala_original_hull.fbx
│  │  │  ├─ textures/
│  │  │  │  ├─ bronce_albedo.jpg
│  │  │  │  ├─ bronce_normal.jpg
│  │  │  │  ├─ etc.jpg
│  │  ├─ materials/
│  │  │  ├─ bronce.vmat
│  │  ├─ oso.vmdl
├─ particles/
│  ├─ particle.vpcf
├─ prefabs/
│  ├─ *.prefab
├─ scenes/
│  ├─ boss1.scene
│  ├─ main_menu.scene
│  ├─ map_1.scene
├─ sounds/
├─ ...
├─ .sbproj
```

* Materiales que se usaran en más de un asset/componente deberán de ser puestos en la carpeta “materiales” para ahorrar recursos, 
* > El jam nos permite utilizar todo asset creado por la organización “facepunch”, esto nos ayudara a minimizar peso del proyecto, y es el principal propósito de asset.party. 