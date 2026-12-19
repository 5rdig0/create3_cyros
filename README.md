# UaiSoccer @Work 2025 – Create 3

Este repositório reúne os códigos da equipe **UaiSoccer** para a **RoboCup @Work 2025**. Eles foram desenvolvidos sobre a plataforma **iRobot Create 3**, com **ROS 2**, e tratam de mapeamento, movimentação e percepção do robô. O sensor de mapeamento é o LiDAR **Unitree L1**.

No ROS, o robô usa o namespace **`Einstein`**. Por isso, os tópicos e ações aparecem como `/Einstein/cmd_vel`, `/Einstein/drive_distance` e assim por diante.

## Pacotes

### `create3_teleop` – Controle manual
- `teleop_k.py`: controla o robô pelo teclado e publica comandos de velocidade em `/Einstein/cmd_vel`. É útil para conduzir o robô enquanto o mapa é gerado.

```bash
ros2 run create3_teleop teleop
```

### `create3_procedures` – Movimentação autônoma
- `movement.py`: executa uma sequência de movimentos (andar uma distância, girar um ângulo ou fazer um arco) usando as ações nativas do Create 3 (`drive_distance`, `rotate_angle` e `drive_arc`). Cada passo da trajetória é definido por um par `(distância, ângulo)` na lista `Procedure`.
- `interfaces/roam.action`: definição de uma ação para seguir trajetórias (em desenvolvimento).

```bash
ros2 run create3_procedures move
```

### `create3_cam` – Câmera e detecção
- `cam.py`: captura a webcam e publica as imagens no tópico `/Einstein/cam`.
- `cam_yolo.py`: igual ao anterior, mas com detecção de objetos pela YOLOv4-tiny (modelo em `dnn_model/`).
- `server.py`: servidor Flask que mostra o vídeo de `/Einstein/cam` no navegador (porta 8080).
- `cam_rs.py`: teste com a câmera Intel RealSense. Detecta objetos azuis, laranjas e rosas por cor e mostra a distância até eles.
- `detection.py`: versão em ROS 2 da detecção por cor com RealSense. Usa a imagem colorida e a de profundidade e publica o resultado em `/Einstein_rs/detect/obstacles`.
- `launch/launch.py` e `launch/st_launch.py`: iniciam o driver da RealSense com cor e profundidade ativadas ou desativadas.

## Mapeamento com o Unitree L1

<!-- Complete esta seção com os pacotes e comandos usados para o LiDAR e o mapeamento -->

## Requisitos

- ROS 2 (Humble) com `irobot_create_msgs`
- Python 3 com `opencv-python`, `numpy`, `cv_bridge` e `flask`
- `pyrealsense2` e `realsense2_camera`, para os scripts da RealSense

## Compilação

Coloque os pacotes dentro de `src/` de um workspace ROS 2 e rode:

```bash
colcon build
source install/setup.bash
```
