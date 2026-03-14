# Unity Singleton Demo

## 简介

演示Unity中的单例模式。

## 教程

### 基础单例

```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance;

    void Awake()
    {
        Instance = this;
    }
}
```

### 泛型单例

```csharp
public static T Instance
{
    get
    {
        if (instance == null)
        {
            instance = FindObjectOfType<T>();
        }
        return instance;
    }
}
```

### DontDestroyOnLoad

跨场景保持单例：
```csharp
DontDestroyOnLoad(gameObject);
```
