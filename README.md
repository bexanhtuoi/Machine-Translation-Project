
## A comparative study of English–Vietnamese neural machine translation

Một dự án so sánh hiệu năng của ba kiến trúc dịch máy: RNN, LSTM và Transformer cho cặp ngôn ngữ Tiếng Anh — Tiếng Việt.

Mục tiêu: xây dựng, huấn luyện và so sánh các mô hình dịch máy tuần tự (sequence-to-sequence) cơ bản (RNN), cải tiến với LSTM và mô hình Transformer hiện đại. Dự án tập trung vào: tiền xử lý dữ liệu, thiết kế mô hình, chiến lược huấn luyện, và đánh giá.

## Cấu trúc repository

- `LSTM/` — Notebook huấn luyện LSTM (`LSTM (Long-Short Term Memory) For Machine Translate.ipynb`) và file mô hình (`lstm.keras`).
- `RNN/` — Notebook huấn luyện RNN (`RNN (Recurrent Neuron Network) For Machine Translate.ipynb`) và file mô hình (`rnn.keras`).
- `Transfomer/` — Notebook cho Transformer (`Transfomer For Machine Translate.ipynb`) và file mô hình (`transformer.pth`).
- `Vietnam-English-Dataset/` — Dữ liệu nguồn (`dataset.json`) và notebook tiền xử lý (`Preprocessing For Machine Translate .ipynb`).

## Dữ liệu

Tập dữ liệu chính nằm trong `Vietnam-English-Dataset/dataset.json`. Mỗi mẫu thường chứa cặp câu (tiếng Việt, tiếng Anh). Notebook tiền xử lý thực hiện: làm sạch chuỗi, chuẩn hóa dấu câu, tách từ/nhãn hóa nếu cần, và chia train/val/test.

Lưu ý: kiểm tra notebook `Preprocessing For Machine Translate .ipynb` để nắm rõ các bước tiền xử lý đã áp dụng trước khi huấn luyện mô hình.

## Tóm tắt các mô hình

- RNN: Kiến trúc cơ bản seq2seq dùng tế bào hồi tiếp (vanilla RNN). Thường gặp vấn đề về vanishing gradients trên chuỗi dài.
- LSTM: Sử dụng tế bào LSTM để khắc phục vanishing gradients và giữ được thông tin dài hạn. Notebook trong `LSTM/` trình bày cấu trúc encoder-decoder, embedding và các siêu tham số chính.
- Transformer: Mô hình attention-based (Vaswani et al.) không dùng hồi tiếp chuỗi theo thời gian, thường cho kết quả tốt hơn trên nhiều tập dữ liệu dịch máy.

Mỗi notebook chứa phần định nghĩa mô hình, vòng huấn luyện, lưu checkpoint, và script để đánh giá trên tập test.

## Siêu tham số và huấn luyện

Mỗi notebook có một khối cấu hình siêu tham số (learning rate, batch size, số epoch, kích thước embedding, hidden size, v.v.). Để so sánh công bằng:

- Giữ nguyên tập train/val/test giữa các mô hình.
- Lưu các checkpoint với tên file rõ ràng để so sánh sau huấn luyện.

## Tài liệu tham khảo

- Vaswani, A., et al. "Attention is All You Need" — Transformer.
- Các hướng dẫn cơ bản về seq2seq, LSTM và đánh giá BLEU.

## Ghi chú và bước tiếp theo

- Notebook hiện có chứa pipeline cơ bản; bạn có thể mở rộng bằng: data augmentation, subword tokenization (BPE/WordPiece), pretrained embeddings, hoặc fine-tune một Transformer lớn.

---


