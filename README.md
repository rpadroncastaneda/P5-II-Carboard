# P5-II-Carboard

## `MoveM.cs` – componente para las setas
Este script debe colocarse en las setas para habilitar su movimiento hacia un `target` cuando se activan. Cambia el color al hacer clic y solo avanza cuando recibe la notificación desde la piedra (ver `TentScript`).

```csharp
using UnityEngine;

public class MoveM : MonoBehaviour
{
    private bool isActive = false;
    private bool isClicked = false;
    public Transform target;
    public TentScript notificador;
    private Color originalColor;
    private Renderer rend;

    void Start()
    {
      notificador.OnActive += Ativated;
      rend = GetComponentInChildren<Renderer>();
      if (rend != null)
      {
          originalColor = rend.material.color;
      }
    }

    void Ativated()
    {
      isActive = !isActive;
    }

    
    void Update()
    {
      if (isClicked && isActive)
      {
        transform.position = Vector3.MoveTowards(transform.position, target.position, 2f * Time.deltaTime);
      }
    }

    public void OnPointerClick()
    {
        isClicked = !isClicked;
        
        if (rend != null)
        {
            if (isClicked)
            {
                rend.material.color = Color.blue;
            }
            else
            {
                rend.material.color = originalColor;
            }
        }
    }

}
```

## `TentScript.cs` – componente para la piedra
Asigna este script a la piedra . Al recibir un clic, emite el evento `OnActive` que despierta a las setas para que puedan desplazarse.

```csharp
using UnityEngine;

public class TentScript : MonoBehaviour
{
    public delegate void mensaje();
    public event mensaje OnActive;
    
    public void OnPointerClick()
    {
        OnActive?.Invoke();
    }
}
```

## Scene

![Setas](img/Select.jpeg)

![Piedra](img/scene.jpeg)