# Launcher Script
This guide will help you get the Mirumoji application running on your system.

> Option 1 - **Using Pre-built Executables:** Download a ready-to-run launcher for your operating system.

> Option 2 - **Running the Python Script Directly:** Run the `launcher.py` script using your own Python environment.

**System Prerequisites**

> **Git:** The launcher uses Git to fetch the application files. [`Download Git`](https://git-scm.com/downloads).

> **Docker Desktop:** Mirumoji runs using Docker containers. Docker Desktop provides the necessary Docker engine and command-line tools.
>   *   [`Download Docker Desktop for Windows`](https://www.docker.com/products/docker-desktop/)
>   *   [`Download Docker Desktop for macOS`](https://www.docker.com/products/docker-desktop/)
>   *   For Linux, follow the official Docker Engine installation guide for your distribution, (for example on Ubuntu : [`Install Docker Engine on Ubuntu`](https://docs.docker.com/engine/install/ubuntu/)). Ensure the Docker daemon is running.

---

## Option 1

The executables already include the necessary Python environment to run the launcher and are more convenient.

> 1 - **Download the Launcher:**
>   *   Go to [`Releases`](https://github.com/svdC1/mirumoji/releases)
>   *   Find the latest release.
>   *   Download the executable for your operating system:
>       *   **Windows:** `mirumoji-launcher-windows.exe`
>       *   **macOS:** `mirumoji-launcher-macos`
>       *   **Linux:** `mirumoji-launcher-linux`
>   *   Save the downloaded file to a convenient location on your computer.

>  2 - **Make the Launcher Executable (macOS and Linux only):**
>   *   **macOS:**
>        1.  Open the Terminal application.
>        2.  Navigate to the directory where you saved the launcher. For example, if it's on your Desktop:
>            ```bash
>            cd ~/Desktop
>            ```
>        3.  Make the file executable:
>            ```bash
>            chmod +x mirumoji-launcher-macos
>            ```
>    *   **Linux:**
>        1.  Open your terminal.
>        2.  Navigate to the directory where you saved the launcher.
>        3.  Make the file executable:
>            ```bash
>            chmod +x mirumoji-launcher-linux
>            ```

> 3 - **Run the Launcher:**
>    *   **Windows:**
>        1.  Open Command Prompt or PowerShell.
>        2.  Navigate to the directory where you saved `mirumoji-launcher-windows.exe`.
>        3.  Run the launcher by typing:
>            ```bash
>            .\mirumoji-launcher-windows.exe launch
>            ```
>    *   **macOS:**
>        1.  In the Terminal (after making it executable), run:
>            ```bash
>            ./mirumoji-launcher-macos launch
>            ```
>            *Security Note:* On newer macOS versions, you might see a security warning the first time you run it because it's a downloaded application. You may need to go to "System Settings" > "Privacy & Security", scroll down, and click "Open Anyway" or allow the app.
>    *   **Linux:**
>        1.  In your terminal (after making it executable), run:
>            ```bash
>            ./mirumoji-launcher-linux launch
>            ```
> 4 - **`.env` Configuration File:**
>    The Mirumoji application requires a `.env` file to be present in the same folder as the `launcher`. This file stores your API keys. The launcher will check for this file and the required keys based on your choices.
>    *   **Required for all setups:**
>        *   `OPENAI_API_KEY=your_openai_api_key_here`
>    *   **Required if NOT using local GPU (i.e., CPU-only mode with Modal for GPU tasks):**
>        *   `MODAL_TOKEN_ID=your_modal_token_id_here`
>        *   `MODAL_TOKEN_SECRET=your_modal_token_secret_here`

> 5 - **Follow On-Screen Instructions:**
>    The launcher will guide you through the rest of the setup process:
>    *   It will clone the main Mirumoji application files into a `mirumoji_workspace` folder.
>    *   It will ask if you want to build Docker images locally or use pre-built ones.
>    *   It will ask if you want to use a GPU-accelerated backend (NVIDIA GPU required for this option).
>    *   It will check for a necessary `.env` configuration file and guide you if it's missing or incomplete.


> 6 - **Starting Services:**
>    Once configured, the launcher will start the Mirumoji Docker services.

> 7 - **Managing Services:**
> After services have started you can manage them in the `Containers` section of your Docker Desktop application.
---

## Option 2

If you don't want to download and run the executables, you can run `launch.py` with your own Python environment.

> **Prerequisites:**
> Python 3.11 or compatible.
> Git and Docker, see Option 1 prerequisites.


> 1 - **Clone Repository**
>    ```bash
>    git clone https://github.com/svdC1/mirumoji.git
>    cd mirumoji 
>    ```

> 2 -  **Install Dependencies:**
>    Install the necessary Python packages:
>    ```bash
>    pip install -r requirements.txt
>    ```

> 3 - **View `.env` file configuration at option 1.**

> 4 - **Run the Launcher Script:**
>    ```bash
>    python launcher.py launch
>    ```

---
## Accessing the Application

Once the containers are running:

-   **Frontend Application:**
    -   Open your web browser and go to you [localhost](http://localhost:4173) at port `4173` where VITE will serve the application in build preview mode.
-   **Backend API (Direct Access):**
    -   The backend API will be accessible at your [localhost](http://localhost:8000) at port `8000` where uvicorn will deploy the API.
    -   The frontend application is configured to communicate with the backend automatically.
    -   If you want to check if the backend is running correctly you can access the [`/health/status`](http://localhost:8000/health/status) endpoint, where you should see the following `JSON` response: `{'status':'ok'}`
---
# Manual Setup
> Please refer to the [`Manual Setup`](https://github.com/svdC1/mirumoji/wiki/Manual-Setup) Page
---
If you encounter any issues, please feel free to open an issue.
