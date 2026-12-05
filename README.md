# PhoWhisper — ggml (whisper.cpp)

Bản chuyển đổi sang định dạng ggml (lượng tử hoá q5_1) của các mô hình nhận dạng giọng nói tiếng Việt
**PhoWhisper** do **VinAI** phát hành, để chạy bằng [whisper.cpp](https://github.com/ggml-org/whisper.cpp) trên điện thoại
(dùng trong app Ghi Giảng).

ggml (q5_1) conversions of VinAI's **PhoWhisper** Vietnamese ASR models, for use with whisper.cpp.

| File | Nguồn gốc / Source |
|---|---|
| `ggml-phowhisper-tiny-q5_1.bin` | [vinai/PhoWhisper-tiny](https://huggingface.co/vinai/PhoWhisper-tiny) |
| `ggml-phowhisper-base-q5_1.bin` | [vinai/PhoWhisper-base](https://huggingface.co/vinai/PhoWhisper-base) |
| `ggml-phowhisper-small-q5_1.bin` | [vinai/PhoWhisper-small](https://huggingface.co/vinai/PhoWhisper-small) |

Tải file ở mục **Releases → models**.

## Thay đổi so với bản gốc / Modifications

Trọng số gốc được chuyển bằng `models/convert-h5-to-ggml.py` của whisper.cpp v1.7.6 (MIT) rồi lượng tử hoá q5_1
bằng công cụ `quantize` của whisper.cpp. Không huấn luyện lại; độ chính xác có thể giảm nhẹ do lượng tử hoá.

Weights converted with whisper.cpp v1.7.6 `convert-h5-to-ggml.py` (MIT) and quantized to q5_1 with whisper.cpp `quantize`.
No retraining; quantization may slightly reduce accuracy.

## Giấy phép / License

Mô hình PhoWhisper: **BSD 3-Clause License, Copyright (c) 2024, VinAI** — toàn văn trong [LICENSE](LICENSE).
Đây là bản phân phối lại không chính thức; VinAI không liên quan và không xác nhận/bảo trợ bản này.

PhoWhisper models: BSD 3-Clause, Copyright (c) 2024, VinAI (see [LICENSE](LICENSE)).
This is an unofficial redistribution; it is not affiliated with or endorsed by VinAI.

## Trích dẫn / Citation

```
@inproceedings{PhoWhisper,
  title     = {{PhoWhisper: Automatic Speech Recognition for Vietnamese}},
  author    = {Thanh-Thien Le and Linh The Nguyen and Dat Quoc Nguyen},
  booktitle = {Proceedings of the ICLR 2024 Tiny Papers track},
  year      = {2024}
}
```

Trang chủ PhoWhisper: https://github.com/VinAIResearch/PhoWhisper
