# Adapter Design Pattern Example

This project is a simple example of the Adapter design pattern in Java.

## Project Structure

The project consists of the following classes:

*   **`Vga`**: An interface for VGA video output.
*   **`Hdmi`**: An interface for HDMI video output.
*   **`VgaImpl1`**: A concrete implementation of the `Vga` interface.
*   **`TV`**: A concrete implementation of the `Hdmi` interface.
*   **`Computer`**: A class that uses a `Vga` interface to display a message.
*   **`AdapterHDMI`**: An adapter class that allows a `Computer` to use an `Hdmi` output by adapting the `Vga` interface to the `Hdmi` interface.
*   **`Main`**: The main class that demonstrates the use of the adapter.

## Class Diagram

```mermaid
classDiagram
    class Vga {
        <<interface>>
    }
    class Hdmi {
        <<interface>>
    }

    class Computer {
        -vga: Vga
        +display(message: String)
    }
    class VgaImpl1 {
        +print(message: String)
    }
    class TV {
        +plot(data: byte[])
    }
    class AdapterHDMI {
        -hdmi: Hdmi
        +print(message: String)
    }

    Vga <|.. VgaImpl1
    Vga <|.. AdapterHDMI
    Hdmi <|.. TV
    Computer --> Vga
    AdapterHDMI --> Hdmi
```