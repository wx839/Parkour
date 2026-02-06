# Isaaclab_Parkour

Isaaclab based Parkour locomotion 

Base model: [Extreme-Parkour](https://extreme-parkour.github.io/)

https://github.com/user-attachments/assets/aa9f7ece-83c1-404f-be50-6ae6a3ba3530


## How to install 

```
cd IsaacLab ## going to IsaacLab
```

```
https://github.com/CAI23sbP/Isaaclab_Parkour.git ## cloning this repo
```

```
cd Isaaclab_Parkour && pip3 install -e .
```

```
cd parkour_tasks && pip3 install -e .
```

## How to train policies

### 1.1. Training Teacher Policy

```
python scripts/rsl_rl/train.py --task Isaac-Extreme-Parkour-Teacher-Unitree-Go2-v0 --seed 1 --headless
```

### 1.2. Training Student Policy

```
python scripts/rsl_rl/train.py --task Isaac-Extreme-Parkour-Student-Unitree-Go2-v0 --seed 1 --headless
```

## How to play your policy 

### 2.1. Pretrained Teacher Policy 

Download Teacher Policy by this [link](https://drive.google.com/file/d/1JtGzwkBixDHUWD_npz2Codc82tsaec_w/view?usp=sharing)


### 2.2. Playing Teacher Policy 

```
python scripts/rsl_rl/play.py --task Isaac-Extreme-Parkour-Teacher-Unitree-Go2-Play-v0 --num_envs 16
```

[Screencast from 2025년 08월 16일 12시 43분 38초.webm](https://github.com/user-attachments/assets/ff1f58db-2439-449c-b596-5a047c526f1f)


### 2.3. Evaluation Teacher Policy

```
python scripts/rsl_rl/evaluation.py --task Isaac-Extreme-Parkour-Teacher-Unitree-Go2-Eval-v0 
```

### 3.1 Pretrained Student Policy 

Download Student Policy by this [link](https://drive.google.com/file/d/1qter_3JZgbBcpUnTmTrexKnle7sUpDVe/view?usp=sharing)

### 3.2. Playing Student Policy 

```
python scripts/rsl_rl/play.py --task Isaac-Extreme-Parkour-Student-Unitree-Go2-Play-v0 --num_envs 16
```

https://github.com/user-attachments/assets/82a5cecb-ffbf-4a46-8504-79188a147c40


### 3.3. Evaluation Student Policy

```
python scripts/rsl_rl/evaluation.py --task Isaac-Extreme-Parkour-Student-Unitree-Go2-Eval-v0 
```

## How to deploy in IsaacLab

[Screencast from 2025년 08월 20일 18시 55분 01초.webm](https://github.com/user-attachments/assets/4fb1ba4b-1780-49b0-a739-bff0b95d9b66)

### 4.1. Deployment Teacher Policy 

```
python scripts/rsl_rl/demo.py --task Isaac-Extreme-Parkour-Teacher-Unitree-Go2-Play-v0 
```


### 4.2. Deployment Student Policy 

```
python scripts/rsl_rl/demo.py --task Isaac-Extreme-Parkour-Student-Unitree-Go2-Play-v0 
```

## Testing your modules

```
cd parkour_test/ ## You can test your modules in here
```

## Visualize Control (ParkourViewportCameraController)

```
press 1 or 2: Going to environment

press 8: camera forward    

press 4: camera leftward   

press 6: camera rightward   

press 5: camera backward

press 0: Use free camera (can use mouse)

press 1: Not use free camera (default)
```


## How to Deploy sim2sim or sim2real

1️⃣ 创建 Python 虚拟环境
创建虚拟环境（Python 3.10）：
conda create -n parkour python=3.10
激活虚拟环境：
conda activate parkour

2️⃣ 安装 PyTorch 2.5.1 + torchvision 0.20.1，CUDA 12.1
pip install torch2.5.1 torchvision0.20.1 --index-url https://download.pytorch.org/whl/cu121

3️⃣ 安装 Isaac Sim 4.5.0
pip install 'isaacsim[all,extscache]==4.5.0' --extra-index-url https://pypi.nvidia.com
isaacsim #验证安装

4️⃣ 安装 IsaacLab 2.1.0
克隆 IsaacLab 仓库：
git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab/
查看可用版本：
git tag
切换到指定版本 v2.1.0：
git checkout v2.1.0
安装 IsaacLab：
./isaaclab.sh --install
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Ant-v0 --headless #验证安装

5️⃣ 安装 IsaacLab_Parkour
注意：必须安装在 IsaacLab 目录下
克隆仓库：
cd IsaacLab
git clone https://github.com/CAI23sbP/Isaaclab_Parkour.git
安装仓库：
cd Isaaclab_Parkour
pip install -e .
安装 parkour_tasks 子模块：
cd parkour_tasks
pip install -e .