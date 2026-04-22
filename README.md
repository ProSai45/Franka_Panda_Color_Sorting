# 🤖 Franka Panda Color Sorting Robot

A **ROS 2-based intelligent color sorting system** powered by the **Franka Emika Panda robotic arm**. This project seamlessly integrates **OpenCV computer vision**, **MoveIt 2 motion planning**, and **Gazebo simulation** to create an autonomous pick-and-place system that detects and sorts colored objects with precision.


---

## ✨ Features

- 🎨 **Color Detection**: Real-time OpenCV-based vision system for Red, Green, and Blue objects
- 🦾 **Motion Planning**: Advanced trajectory planning using MoveIt 2
- 🎯 **Autonomous Operation**: Complete pick-and-place automation with gripper control
- 🔄 **Dynamic Target Selection**: Switch between colors without restarting the system
- 📊 **Visual Feedback**: Integrated RViz visualization for motion planning and execution
- 🐳 **Docker Ready**: Pre-configured container for instant deployment

---

## 🎯 What You'll Learn

- Setting up a complete ROS 2 robotic system from scratch
- Integrating computer vision with robotic manipulation
- Motion planning and execution with MoveIt 2
- Using PyMoveIt2 for high-level Python control
- Building modular ROS 2 packages
- Docker containerization for robotics applications

---

## 📋 Table of Contents

1. [🐳 Quick Start with Docker (Recommended)](#-quick-start-with-docker-recommended)
2. [💻 Manual Installation on Local PC](#-manual-installation-on-local-pc)
3. [🎮 Running the Project](#-running-the-project)
4. [⚠️ Troubleshooting](#️-troubleshooting)
5. [📚 References](#-references)

---

# 🐳 Quick Start with Docker (Recommended)

Get up and running in minutes with our pre-built Docker image! This method eliminates dependency conflicts and provides a consistent, production-ready environment.

## Prerequisites

- **Docker** installed on your system
- **X11 display server** (included in most Linux distributions)
- **4GB+ free disk space** for the Docker image
- **Stable internet connection** for pulling the image

---

## 🔧 Step 1: Install Docker

### On Ubuntu/Debian Linux:

**1.1 Set up Docker's apt repository:**
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

**1.2 Install Docker packages:**
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

**1.3 Post-installation steps (Run Docker without sudo):**
```bash
# Create docker group (if not exists)
sudo groupadd docker

# Add your user to the docker group
sudo usermod -aG docker $USER

# Activate the changes to groups
newgrp docker

# Log out and back in for changes to take effect
```

**1.4 Verify Docker installation:**
```bash
docker run hello-world
```
✅ **Success!** You should see "Hello from Docker!" message.

---

### On Windows:

1. Download **Docker Desktop** from: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Run the installer and follow the setup wizard
3. Enable **WSL 2** integration when prompted
4. Restart your computer
5. Install **VcXsrv** or **X410** for GUI support

---

### On macOS:

1. Download **Docker Desktop** from: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Drag Docker to Applications folder
3. Launch Docker Desktop
4. Install **XQuartz** for X11 support: `brew install --cask xquartz`

---

## 🖥️ Step 2: Enable GUI Support

Docker containers need permission to access your display for RViz and Gazebo visualization.

```bash
xhost +local:docker
```

**Note:** Run this command each time you restart your computer before launching the container.

---

## 🚀 Step 3: Run the Docker Container

Pull and start the pre-configured container with all dependencies:

```bash
docker run -it --rm \
  --name franka_panda_color_sorter \
  --network host \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  curiousutkarsh/franka_panda_color_sorter:humble bash
```

**Command Breakdown:**
- `--name franka_panda_color_sorter` → Assign a friendly container name
- `--network host` → Share host network for seamless ROS 2 communication
- `-e DISPLAY=$DISPLAY` → Pass display variable for GUI applications
- `-v /tmp/.X11-unix:/tmp/.X11-unix:rw` → Mount X11 socket for graphics
- `curiousutkarsh/franka_panda_color_sorter:humble` → Pre-built Docker image
- `bash` → Start interactive shell

🎉 **You're now inside the Docker container!** The workspace is pre-built and ready to use.

---

## 🎮 Step 4: Launch the System

Once inside the container, open **two terminal sessions**:

### Terminal 1: Launch the Complete System

```bash
# Inside Docker container
source install/setup.bash
ros2 launch panda_bringup pick_and_place.launch.py
```

This launches:
- ✅ Gazebo simulation with Panda robot
- ✅ RViz motion planning visualization
- ✅ Camera and color detection node
- ✅ MoveIt 2 motion planning server
- ✅ Robot controllers

**Wait for all nodes to initialize** (you'll see "Ready to plan" messages)

---

### Terminal 2: Run Pick-and-Place Node

Open a new terminal and attach to the running container:

```bash
docker exec -it franka_panda_color_sorter bash
```

Inside the new terminal:

```bash
source install/setup.bash
ros2 run pymoveit2 pick_and_place.py --ros-args -p target_color:=R
```

**Color Options:**
- `target_color:=R` → Sort Red objects
- `target_color:=G` → Sort Green objects  
- `target_color:=B` → Sort Blue objects

🎯 **Watch the robot detect, pick, and place objects automatically!**

---

## 🔄 Step 5: Managing the Container

### Switch Target Color:

Stop the pick-and-place node (`Ctrl+C`) and rerun with a new color:

```bash
ros2 run pymoveit2 pick_and_place.py --ros-args -p target_color:=G
```

### Stop the Container:

```bash
# From host terminal (outside Docker)
docker stop franka_panda_color_sorter
```

### Restart Existing Container:

```bash
docker start franka_panda_color_sorter
docker exec -it franka_panda_color_sorter bash
```

### Remove Container:

```bash
docker stop franka_panda_color_sorter
docker rm franka_panda_color_sorter
```

### Pull Latest Image:

```bash
docker pull curiousutkarsh/franka_panda_color_sorter:humble
```

---

## 🛠️ Useful Docker Commands

| Command | Purpose |
|---------|---------|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker images` | List downloaded images |
| `docker system prune` | Clean up unused containers/images |
| `docker logs franka_panda_color_sorter` | View container logs |
| `docker exec -it franka_panda_color_sorter bash` | Attach new terminal |

---

