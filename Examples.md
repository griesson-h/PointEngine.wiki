#examples & preview

<img width="400" height="250" alt="Screenshot 2025-12-04 185854" src="https://github.com/user-attachments/assets/3f362997-6730-4086-bf7f-9d625621900d" />
<img width="400" height="250" alt="Screenshot 2025-12-03 234104" src="https://github.com/user-attachments/assets/f8040001-1cd9-4ba0-988f-136d41322bae" />
<img width="400" height="250" alt="Screenshot 2025-12-03 233324" src="https://github.com/user-attachments/assets/3ebdf1bc-7411-4aac-a1d5-1728f1b90869" />

## object creation:

### object creation (for example plushi miku) 

```cpp
Mesh* miku = nullptr
miku = new Mesh
mikuPlush->transform.position = {0, 0, 0};
mikuPlush->material.LoadTexture("resources/Models/miku/miku.png");
mikuPlush->model.loadOBJ("resources/Models/miku/miku.obj");
mikuPlush->model.setupMesh();
AddGameObject(mikuPlush); 
```

