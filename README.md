# mini-project
### DATE : 10/04/2026
### AIM:
To create a simple car steering game in Unity where the car moves forward, steers left and right, and detects collision with obstacles to stop the game.

### Algorithm:
Open Unity Hub and create a new 3D Project (e.g., SteeringGame).
Create the Car Object
In Hierarchy → Right-click → 3D Object → Cube
Rename it to Car
Set Position → (0, 0.5, 0)
Create the Road
Right-click → 3D Object → Plane
Rename it to Road
Scale it to (10, 1, 50)
Create Obstacles
Right-click → 3D Object → Cube
Rename it to Obstacle
Duplicate and place multiple obstacles in front of the car
Assign Tag to Obstacles
Select obstacle → Tag → Add Tag → “Obstacle”
Assign tag to all obstacles
Add Components
Car → Add Box Collider
Car → Add Rigidbody
Disable Gravity and freeze rotation (X, Z)
Create Script
In Assets → Right-click → Create → C# Script
Name it CarController
Write Movement and Collision Code
Attach Script
Drag & drop script to Car object
Run the Game
Click ▶ Play
Stop the Game
Click Play again

### PROGRAM
```
using UnityEngine;

public class CarController : MonoBehaviour
{
    public float speed = 10f;
    public float turnSpeed = 100f;

    void Update()
    {
        // Move forward
        transform.Translate(Vector3.forward * speed * Time.deltaTime);

        // Steering
        float h = Input.GetAxis("Horizontal");
        transform.Rotate(Vector3.up * h * turnSpeed * Time.deltaTime);
    }

    void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.tag == "Obstacle")
        {
            Debug.Log("Game Over");
            Time.timeScale = 0;
        }
    }
}
```
### OUTPUT

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5c1456e7-0884-4307-917d-8c42961038da" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1ab9b8a4-1b94-42af-a3d3-fa347088afe1" />
<img width="1906" height="1079" alt="image" src="https://github.com/user-attachments/assets/0c9c8fd7-8782-4170-abdb-14a0d4467455" />


