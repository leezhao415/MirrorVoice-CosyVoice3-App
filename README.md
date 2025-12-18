# 🎙️ CosyVoice — 基于大语言模型的先进文本转语音系统

![CosyVoice Banner](https://svg-banners.vercel.app/api?type=origin&text1=CosyVoice🤠&text2=Text-to-Speech%20💖%20Large%20Language%20Model&width=800&height=210)

**CosyVoice** 是一个基于大语言模型（LLM）的高质量、零样本多语言文本转语音（TTS）系统，支持跨语言语音克隆、发音控制、流式推理和丰富指令调节。

---

## 🔥 最新版本：Fun-CosyVoice 3.0

- **官网演示**：[Fun-CosyVoice 3.0 Demo](https://funaudiollm.github.io/cosyvoice3/)
- **论文**：[arXiv:2505.17589](https://arxiv.org/abs/2505.17589)
- **ModelScope 空间**：[Fun-CosyVoice3-0.5B](https://www.modelscope.cn/studios/FunAudioLLM/Fun-CosyVoice3-0.5B)
- **评估工具**：[CV3-Eval](https://github.com/FunAudioLLM/CV3-Eval)
- **官方博客**：[https://funaudiollm.github.io](https://funaudiollm.github.io)

> 👉 **Fun-CosyVoice 3.0 在内容一致性、说话人相似度和韵律自然度上全面超越 CosyVoice 2.0！**

---

## 🌍 核心特性

### ✅ 多语言与方言支持
- **9 种主流语言**：中文、英文、日语、韩语、德语、西班牙语、法语、意大利语、俄语  
- **18+ 中文方言/口音**：广东话、闽南语、四川话、东北话、陕西话、山西话、上海话、天津话、山东话、宁夏、甘肃等  
- **零样本跨语言语音克隆**：无需目标语言语音数据即可合成

### ✅ 高质量语音合成
- **内容一致性 & 韵律自然度**：SOTA 水平
- **发音 Inpainting**：支持中文拼音与英文 CMU 音素级别的发音精细控制
- **智能文本归一化**：自动处理数字、符号、缩写等，无需传统前端模块

### ✅ 高效流式推理
- **双流支持**：文本输入流 + 音频输出流
- **低延迟**：端到端延迟低至 **150ms**（高质量音频）

### ✅ 指令驱动（Instruct）
支持通过自然语言指令控制：
- 语言 / 方言  
- 情感（开心、严肃、温柔等）  
- 语速、音量、停顿等

---

## 📊 评估结果（CER / WER，越低越好）

| 模型                           | 中文 CER ↓ | 英文 WER ↓ | 难例 CER ↓ |
| ------------------------------ | ---------- | ---------- | ---------- |
| **Human**                      | 1.26       | 2.14       | —          |
| **Fun-CosyVoice3-0.5B (base)** | 1.21       | 2.24       | 6.71       |
| **Fun-CosyVoice3-0.5B (RL)**   | **0.81**   | **1.68**   | **5.44**   |
| CosyVoice2                     | 1.45       | 2.57       | 6.83       |
| MiniMax-Speech                 | 0.83       | 1.65       | —          |
| IndexTTS2                      | 1.01       | 1.52       | 7.12       |

> RL 模型显著优于多数商业系统，在高难度场景下表现更鲁棒。

---

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone --recursive https://github.com/FunAudioLLM/CosyVoice.git
cd CosyVoice
```

### 2. 创建 Conda 环境
```bash
conda create -n cosyvoice -y python=3.10
conda activate cosyvoice
pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/ --trusted-host=mirrors.aliyun.com
```

> 💡 如遇 `sox` 依赖问题：
> - Ubuntu: `sudo apt-get install sox libsox-dev`
> - CentOS: `sudo yum install sox sox-devel`

### 3. 下载预训练模型
```python
from modelscope import snapshot_download

snapshot_download('FunAudioLLM/Fun-CosyVoice3-0.5B-2512', local_dir='pretrained_models/Fun-CosyVoice3-0.5B')
snapshot_download('iic/CosyVoice2-0.5B', local_dir='pretrained_models/CosyVoice2-0.5B')
snapshot_download('iic/CosyVoice-300M', local_dir='pretrained_models/CosyVoice-300M')
# 可选：下载 ttsfrd 以获得更优文本归一化
snapshot_download('iic/CosyVoice-ttsfrd', local_dir='pretrained_models/CosyVoice-ttsfrd')
```

> 如需安装 `ttsfrd`（非必需）：
> ```bash
> cd pretrained_models/CosyVoice-ttsfrd/
> unzip resource.zip
> pip install ttsfrd_dependency-0.1-py3-none-any.whl
> pip install ttsfrd-0.4.2-cp310-cp310-linux_x86_64.whl
> ```

### 4. 运行示例
```bash
python example.py
```

---

## 🖥️ Web 演示

启动本地 Web UI（默认使用 CosyVoice-300M）：
```bash
python webui.py --port 50000 --model_dir pretrained_models/CosyVoice-300M
```
> 替换 `--model_dir` 可使用 SFT 或 Instruct 版本。

---

## ⚙️ 高级用法

### ✅ 支持 vLLM 加速（仅限 CosyVoice2）
```bash
conda create -n cosyvoice_vllm --clone cosyvoice
conda activate cosyvoice_vllm
pip install vllm==0.9.0 transformers==4.51.3 -i https://mirrors.aliyun.com/pypi/simple/
python vllm_example.py
```

### ✅ 服务部署（Docker + FastAPI/gRPC）
```bash
cd runtime/python
docker build -t cosyvoice:v1.0 .

# FastAPI 服务
docker run -d --runtime=nvidia -p 50000:50000 cosyvoice:v1.0 \
  /bin/bash -c "cd /opt/CosyVoice/CosyVoice/runtime/python/fastapi && python3 server.py --port 50000 --model_dir iic/CosyVoice-300M && sleep infinity"

# 客户端调用
cd fastapi && python3 client.py --port 50000 --mode instruct
```

### ✅ TensorRT-LLM 加速（CosyVoice2）
> 提供 **4 倍推理加速**
```bash
cd runtime/triton_trtllm
docker compose up -d
```

---

## 🗓️ 开发路线图（Roadmap）

- ✅ **2025/12**：发布 Fun-CosyVoice3-0.5B 基础模型、RL 模型及训练/推理脚本  
- ✅ **2025/08**：集成 NVIDIA TensorRT-LLM 支持，CosyVoice2 GRPO 训练  
- ✅ **2025/05**：支持 vLLM 推理  
- ✅ **2024/12**：发布 25Hz CosyVoice2-0.5B  
- ✅ **2024/09–07**：流式推理、RAS 采样、Flow Matching、FastAPI 等核心功能上线

---

## 📄 引用

如果你在研究或产品中使用了 CosyVoice，请引用以下论文：

```bibtex
@article{cosyvoice3,
  title={Fun-CosyVoice 3.0: Zero-Shot Multilingual Neural TTS with LLM-Based Prosody Control},
  author={FunAudioLLM Team},
  journal={arXiv preprint arXiv:2505.17589},
  year={2025}
}
```

---

## 🙌 致谢

特别感谢 NVIDIA 的 **Yuekai Zhang** 对 TensorRT-LLM 集成与训练框架的贡献！

---

> 📌 **推荐使用 `Fun-CosyVoice3-0.5B` 获取最佳语音质量与功能支持！**

---

如需更多细节，请查看 [官方示例代码](./example.py) 或访问 [项目主页](https://funaudiollm.github.io)。