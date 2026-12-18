# SRU Navigation Learning - RL Training Framework

[Paper](https://arxiv.org/abs/2506.05997) | [Website](https://michaelfyang.github.io/sru-project-website/)

**📌 Important Note**: This repository contains the RL training framework for the SRU navigation project, providing neural network architectures and on-policy training algorithms (PPO/MDPO). This repository does not include the simulation environments or task definitions. See the [project website](https://michaelfyang.github.io/sru-project-website/) for the complete navigation system.

## Go2 Air + D435i 复现

本仓库保留 [ETH 发布的 SRU 学习代码](https://github.com/leggedrobotics/sru-navigation-learning/tree/760e7b154deb08117fd6cf5e0c0daa32bc02ef3d/rsl_rl)。将它和带有 Go2 任务的 `sru-navigation-sim` 放在同一个父目录。仿真仓库中的 `README.md` 介绍了准备资源、最小训练与正式训练的步骤。`environment/` 存放本次验证的版本信息。服务器环境适配可使用仿真仓库根目录的 `SERVER_SETUP_PROMPT.md`。

## Overview

End-to-end RL training framework for visual navigation with SRU (Spatially-Enhanced Recurrent Units) architecture. This repository extends the original [rsl_rl](https://github.com/leggedrobotics/rsl_rl) framework with:

- **SRU Architecture**: Advanced recurrent networks with spatial transformation operations for implicit spatial memory
- **Attention Mechanisms**: Self-attention and cross-attention modules for multimodal fusion
- **Training Algorithms**: PPO, SPO, and MDPO (with Deep Mutual Learning) implementations
- **Multi-Camera Support**: Native handling of 1-2 camera inputs with proper masking

This framework is designed to train navigation policies that achieve 23.5% improvement over standard RNNs and enable zero-shot sim-to-real transfer.

## What's Included

✅ **Neural Network Architectures**
- ActorCriticSRU: SRU-based policy network with attention mechanisms
- LSTM_SRU: Core recurrent unit with spatial transformation gates
- Cross-attention fusion module for vision + proprioception
- 3D positional encoding for volumetric features

✅ **RL Training Algorithms**
- PPO (Proximal Policy Optimization)
- SPO (Symmetric Policy Optimization)
- MDPO (Multi-Distillation Policy Optimization with Deep Mutual Learning)
- MUON optimizer support for stable training with reduced memory usage (newly added, not in original paper)

✅ **Training Infrastructure**
- GPU-accelerated training pipeline
- Rollout storage with hidden state tracking
- Temporally consistent dropout across trajectories
- Multi-sensor observation handling

✅ **Model Export**
- JIT export for PyTorch deployment
- ONNX export for cross-platform inference (C++, ROS, TensorRT)
- Explicit hidden state I/O for recurrent models in ONNX format

✅ **Logging & Monitoring**
- Tensorboard integration
- Weights & Biases support
- Neptune logging

## What's NOT Included

❌ Simulation environments (Isaac Lab tasks, maze generation, terrain)
❌ Task definitions (observation spaces, reward functions, action interfaces)
❌ Robot models and locomotion policies
❌ Depth encoder pretraining infrastructure

**Note**: The simulation environment must be installed separately. See [sru-navigation-sim](https://github.com/leggedrobotics/sru-navigation-sim) for the IsaacLab extension.

## Architecture

The repository is organized as follows:

```
sru-navigation-learning/
├── config/                    # Training configuration files
│   └── dummy_config.yaml      # Example PPO configuration
├── rsl_rl/                    # Main Python package
│   ├── algorithms/            # RL algorithms
│   │   ├── ppo.py             # Proximal Policy Optimization
│   │   ├── spo.py             # Symmetric Policy Optimization
│   │   └── mdpo.py            # Multi-Distillation Policy Optimization
│   ├── modules/               # Neural network architectures
│   │   ├── actor_critic.py              # Basic MLP actor-critic
│   │   ├── actor_critic_recurrent.py    # RNN-based actor-critic
│   │   ├── actor_critic_sru.py          # SRU architecture (primary)
│   │   └── normalizer.py                # Observation normalization
│   ├── networks/              # Network components
│   │   └── sru_memory/        # SRU memory modules
│   │       ├── lstm_sru.py              # LSTM with SRU gating
│   │       └── attention.py             # Cross-attention fusion with 3D positional encoding
│   ├── runners/               # Training orchestration
│   │   └── on_policy_runner.py          # Main training loop
│   ├── storage/               # Experience replay
│   │   └── rollout_storage.py           # Trajectory buffer
│   ├── env/                   # Environment interface
│   │   └── vec_env.py                   # Vectorized environment wrapper
│   └── utils/                 # Utilities
│       ├── trajectory_handler.py        # Padding/unpadding helpers
│       └── logging.py                   # Logging utilities
├── licenses/                  # Dependency licenses
├── setup.py                   # Package installation
├── pyproject.toml             # Project configuration
└── README.md                  # This file
```

### Key Components

**ActorCriticSRU** ([rsl_rl/modules/actor_critic_sru.py](rsl_rl/modules/actor_critic_sru.py))
- Dual-input architecture: depth images + proprioceptive information
- Processing pipeline: Self-attention → Cross-attention → SRU → MLP
- Separate actor and critic networks with shared depth encoder
- Time embedding for critic value estimation
- Supports 1-2 camera inputs with automatic padding/masking

**LSTM_SRU** ([rsl_rl/networks/sru_memory/lstm_sru.py](rsl_rl/networks/sru_memory/lstm_sru.py))
- Multi-layer LSTM with SRU-style spatial transformation gates
- Polynomial refinement for forget gate (from research paper)
- Element-wise transformation operations for spatial memory
- Orthogonal weight initialization

**CrossAttentionFuseModule** ([rsl_rl/networks/sru_memory/attention.py](rsl_rl/networks/sru_memory/attention.py))
- Fuses volumetric (image) features with proprioceptive state
- Self-attention → Feed-forward → Cross-attention architecture
- 3D positional encoding for spatial awareness
- Efficient batched attention outside RNN loop

**Training Algorithms** ([rsl_rl/algorithms/](rsl_rl/algorithms/))
- PPO: Standard clipped policy optimization with value loss
- MDPO: Deep Mutual Learning with KL-divergence distillation between two networks
- Adaptive and fixed learning rate schedules

## Installation

### Go2 simulation with Isaac Lab

Use the paired Go2 simulation checkout with Isaac Sim 4.5.0, Isaac Lab 2.1.1 and Python 3.10. Start in this learning repository with an Isaac Lab environment activated or `ISAACLAB_PATH` set to the Isaac Lab checkout.

```bash
cd ../sru-navigation-sim
bash run.sh env
bash run.sh assets
bash run.sh check
bash run.sh dev
```

The launcher puts this checkout first on the learning package search path for the current process. Leave the shared Isaac Lab installation intact. For a different directory layout, set `LEARNING_REPO` to the absolute path of this repository. Verify that the check prints the expected `rsl_rl/__init__.py` path and `PASS check`. The development run performs two PPO iterations.

### Standalone regression tests

Run these commands from the learning repository with Python 3.10. The isolated environment is optional if you already have the dependencies. These tests exercise the learning code without starting Isaac Sim.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m pytest -q tests
```

## Usage

### Configuration

Training hyperparameters are specified in YAML configuration files. See [config/dummy_config.yaml](config/dummy_config.yaml) for an example PPO configuration.

Key parameters:
- `policy`: Network architecture configuration (SRU layers, attention heads, hidden dimensions)
- `algorithm`: PPO/MDPO hyperparameters (learning rate, entropy coefficient, clip range)
- `runner`: Training settings (number of steps per rollout, max iterations)

### Training

The typical training workflow with a compatible environment:

```python
from rsl_rl.runners import OnPolicyRunner
from your_env import YourNavigationEnv  # From simulation package

# Initialize environment
env = YourNavigationEnv(num_envs=4096)

# Create runner with configuration
runner = OnPolicyRunner(env, config, device='cuda:0')

# Train
runner.learn(num_learning_iterations=10000)
```

### Logging

The framework supports multiple logging backends configured through the `logger` parameter:
- **Tensorboard**: https://www.tensorflow.org/tensorboard/
- **Weights & Biases**: https://wandb.ai/site
- **Neptune**: https://docs.neptune.ai/

### Model Export

Export trained policies for deployment:

```python
# Load trained model
policy = ActorCriticSRU(...)
policy.load_state_dict(torch.load("checkpoint.pt"))

# Export to JIT (PyTorch deployment)
policy.export_jit(path="./exported", filename="policy.pt", normalizer=obs_normalizer)

# Export to ONNX (C++, ROS, TensorRT deployment)
policy.export_onnx(path="./exported", filename="policy.onnx", normalizer=obs_normalizer)
```

**ONNX Export Notes for Recurrent Models**:
- Hidden states are exposed as explicit inputs/outputs (`h_in`, `c_in` → `h_out`, `c_out`)
- Initialize hidden states to zeros at episode start
- Pass updated hidden states back as inputs for the next timestep

## Key Features

### SRU-Specific Enhancements

1. **Spatial Transformation Gates**: Element-wise multiplication operations enabling implicit spatial memory from egocentric observations

2. **Multi-Camera Fusion**: Native support for multiple depth cameras with proper padding, masking, and attention mechanisms

3. **Temporally Consistent Dropout**: Dropout masks maintained across trajectory timesteps for stable training

4. **Efficient Attention**: Batched self-attention and cross-attention computed outside RNN loop for computational efficiency

5. **Deep Mutual Learning**: MDPO algorithm with KL-divergence distillation between dual networks

6. **MUON Optimizer Integration**: Momentum Orthogonalized by Newton-schulz optimizer for hidden weight layers
   - Uses Newton-Schulz iteration for efficient orthogonalization in bfloat16
   - Reduces memory usage compared to Adam optimizer
   - Provides more stable training dynamics for deep networks
   - Automatically separates hidden weights (optimized with MUON) from biases/gains (optimized with AdamW)

### Performance

- **23.5%** improvement over standard RNNs (LSTM/GRU)
- **29.6%** advantage vs. explicit mapping approaches
- **105%** better than stacked-frame baselines
- **2.5x** improvement in challenging stair environments
- Zero-shot sim-to-real transfer with no fine-tuning

## Related Projects

| Repository | Description |
|------------|-------------|
| [sru-pytorch-spatial-learning](https://github.com/leggedrobotics/sru-pytorch-spatial-learning) | Core SRU PyTorch module (standalone) |
| [sru-navigation-sim](https://github.com/leggedrobotics/sru-navigation-sim) | IsaacLab simulation environments |
| [sru-depth-pretraining](https://github.com/leggedrobotics/sru-depth-pretraining) | Self-supervised depth encoder pretraining |
| [sru-robot-deployment](https://github.com/leggedrobotics/sru-robot-deployment) | Real robot deployment (ROS2, Gazebo) |

## Citation

If you use this code in your research, please cite:

```bibtex
@article{yang2025sru,
  author = {Yang, Fan and Frivik, Per and Hoeller, David and Wang, Chen and Cadena, Cesar and Hutter, Marco},
  title = {Spatially-enhanced recurrent memory for long-range mapless navigation via end-to-end reinforcement learning},
  journal = {The International Journal of Robotics Research},
  year = {2025},
  doi = {10.1177/02783649251401926},
  url = {https://doi.org/10.1177/02783649251401926}
}
```

## Contribution Guidelines

For documentation, we adopt the [Google Style Guide](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for docstrings.

We use the following tools for maintaining code quality:

- [pre-commit](https://pre-commit.com/): Runs formatters and linters over the codebase
- [black](https://black.readthedocs.io/en/stable/): Code formatter
- [flake8](https://flake8.pycqa.org/en/latest/): Style checker

To set up pre-commit hooks:

```bash
# Installation (one time)
pre-commit install

# Run on all files
pre-commit run --all-files
```

## Credits

This repository is built upon [rsl_rl](https://github.com/leggedrobotics/rsl_rl) from ETH Zurich Robotic Systems Lab and NVIDIA.

**Original rsl_rl Maintainers**: David Hoeller and Nikita Rudin
**SRU Extension**: Fan Yang
**Affiliation**: Robotic Systems Lab, ETH Zurich
**Contact**: fanyang1@ethz.ch

## License

This project is licensed under the **BSD-3-Clause License** - see the [LICENSE](LICENSE) file for details.

See [licenses/](licenses/) directory for dependency licenses.
