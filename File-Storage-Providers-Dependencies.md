```mermaid
 graph BT;
 B1[FileStorage.Infrastructure] --> A1[FileStorage.Domain];
 C1[FileStorage.FileSystem] --> B1[FileStorage.Infrastructure];
 D1[FileStorage.Azure] --> B1[FileStorage.Infrastructure];
```