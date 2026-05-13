---
name: bailian-speech_processing-troubleshooting
description: |
  本故障排查指南帮助用户诊断和解决百炼语音处理（Speech Processing）服务中的常见问题，包括语音识别失败、服务弃用迁移、音频质量问题、超时错误等。涵盖从SenseVoice迁移至替代方案（如Paraformer/Fun-ASR或Qwen语音识别）的指导，以及相关错误码、权限配置和性能调优建议。
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,语音识别错误,speech recognition error,ASR错误,ASR error,识别失败,recognition failure,音频质量,audio quality,延迟,latency,超时,timeout
---

# 百炼 语音处理 (Speech Processing) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| SenseVoice服务已弃用导致识别失败 | 请求返回错误或服务不可用 | High | 迁移到Paraformer/Fun-ASR或Qwen语音识别服务 |
| 音频文件格式或质量不支持 | 识别结果为空或错误率高 | Medium | 使用推荐格式（如WAV/PCM）并确保采样率符合要求 |
| 请求超时或延迟过高 | API响应时间超过预期或连接中断 | Medium | 调整超时设置，检查网络连通性，优化音频长度 |

## 问题详解 (Problem Details)

### Problem 1: SenseVoice服务已弃用导致识别失败

**症状 (Symptoms)**
- Error message: `Service SenseVoice is deprecated and no longer available`
- Behavior: 调用语音识别接口时返回404或服务不可用错误
- Context: 用户仍在使用旧版SenseVoice音频文件识别接口

**原因 (Root Cause)**
- 百炼平台已正式弃用SenseVoice音频文件识别服务，不再接受新请求
- 该服务被更先进的语音识别模型（如Paraformer/Fun-ASR或Qwen语音识别）替代

**解决方案 (Solution)**
1. 停止使用SenseVoice相关API端点
2. 迁移到推荐的替代方案：
   - 使用 **Paraformer/Fun-ASR** 模型进行语音识别（适用于通用场景）
   - 或使用 **Qwen语音识别** 服务（适用于与通义千问生态集成的场景）
3. 参考最新API文档更新代码，示例如下：

```python
# 示例：使用Qwen语音识别（需替换为实际endpoint和认证方式）
import requests

url = "https://dashscope.aliyuncs.com/api/v1/services/audio/transcription"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "model": "qwen-audio-turbo",
    "input": {
        "audio_url": "https://your-audio-file.wav"
    }
}
response = requests.post(url, headers=headers, json=data)
print(response.json())
```

**验证 (Verification)**
- 成功调用新API并返回有效的转录文本
- 响应中包含`"status": "success"`或类似成功标识
- 无`deprecated`或`unsupported service`相关错误

---

### Problem 2: 音频文件格式或质量不支持

**症状 (Symptoms)**
- Error message: `Unsupported audio format` 或 `Audio quality too low for recognition`
- Behavior: 识别结果为空、乱码或错误率显著升高
- Context: 上传了MP3、M4A等非标准格式，或音频采样率低于16kHz

**原因 (Root Cause)**
- 百炼语音识别服务对输入音频有明确格式要求（如WAV/PCM，单声道，16kHz采样率）
- 压缩格式（如MP3）或低质量录音会导致特征提取失败

**解决方案 (Solution)**
1. 将音频转换为支持的格式：
   - 使用FFmpeg转换为16kHz单声道WAV：
   
```bash
ffmpeg -i input.mp3 -ar 16000 -ac 1 -f wav output.wav
```

2. 确保音频清晰、无背景噪音，说话人语音占主导
3. 在API请求中明确指定音频格式（如适用）：

```json
{
  "input": {
    "audio_url": "https://example.com/output.wav",
    "format": "wav",
    "sample_rate": 16000
  }
}
```

**验证 (Verification)**
- 转换后的音频可被正常识别
- 识别准确率显著提升（可通过人工校验或WER指标评估）

---

### Problem 3: 请求超时或延迟过高

**症状 (Symptoms)**
- Error message: `Request timeout` 或 `Connection timed out`
- Behavior: API调用长时间无响应后失败，尤其在处理长音频时
- Context: 音频文件超过30秒，或网络环境不稳定

**原因 (Root Cause)**
- 默认超时设置较短（通常30秒），无法处理长音频或高负载请求
- 客户端与服务端之间的网络延迟或丢包

**解决方案 (Solution)**
1. 增加客户端超时时间（以Python requests为例）：

```python
response = requests.post(url, headers=headers, json=data, timeout=60)  # 设置60秒超时
```

2. 对于长音频（>60秒），建议分段处理或使用异步识别接口（如支持）
3. 检查网络连通性，确保能稳定访问`dashscope.aliyuncs.com`

**验证 (Verification)**
- 长音频请求在合理时间内返回结果
- 无超时错误，且响应时间与音频长度成比例

## 常见问题 (FAQ)

**Q: 如何确认当前使用的是否是已弃用的SenseVoice服务？**  
A: 检查API请求的端点或模型名称。若包含`sensevoice`或文档明确标注“即将下线”，则需立即迁移到Paraformer/Fun-ASR或Qwen语音识别服务。

**Q: 语音识别支持哪些音频格式和参数？**  
A: 推荐使用WAV或PCM格式，单声道，采样率为16kHz。不建议使用MP3、M4A等压缩格式，除非服务文档明确支持。

**Q: 如何调试语音识别准确率低的问题？**  
A: 首先确保音频质量良好（清晰、无回声、无背景音乐）；其次检查是否使用了正确的语言模型；最后可尝试开启标点恢复或热词功能（如服务支持）以提升特定场景效果。

**Q: 是否支持实时流式语音识别？**  
A: 当前文档未提及流式识别能力，建议使用文件上传方式进行同步识别。如有实时需求，请查阅百炼平台最新语音处理文档确认是否上线相关功能。

**Q: 迁移过程中如何保证业务连续性？**  
A: 建议采用灰度迁移策略：先对部分流量切换至新模型，验证效果后再全量切换。同时保留旧接口的降级逻辑，直至完全下线。