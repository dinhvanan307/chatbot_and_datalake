# 🏥 Trợ lý Y tế Thông minh (AI Health Assistant)

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.x-green.svg)
![Dify](https://img.shields.io/badge/AI-Dify-purple.svg)
![Status](https://img.shields.io/badge/Status-Development-orange.svg)

> **Lưu ý quan trọng:** Ứng dụng này chỉ mang tính chất tham khảo và hỗ trợ tra cứu thông tin. Không sử dụng thay thế cho chẩn đoán hoặc điều trị từ bác sĩ chuyên khoa.

## 📖 Giới thiệu

**Health Assistant** là ứng dụng Chatbot tư vấn sức khỏe được xây dựng dựa trên sức mạnh của **Large Language Model (LLM)** thông qua nền tảng **Dify**, kết hợp với giao diện web tùy chỉnh bằng **Python (Flask)**.

Dự án nhằm mục đích cung cấp thông tin y tế sơ bộ, hướng dẫn sơ cấp cứu và giải thích các thuật ngữ y học một cách dễ hiểu, nhanh chóng cho người dùng.

## 🚀 Tính năng chính

* **Tư vấn triệu chứng:** Phân tích triệu chứng người dùng cung cấp và đưa ra dự đoán sơ bộ.
* **Hướng dẫn sơ cứu:** Cung cấp quy trình xử lý nhanh cho các trường hợp khẩn cấp (bỏng, đứt tay, sốt cao...).
* **Kiến thức Y khoa (RAG):** Tích hợp kho dữ liệu y tế chuẩn xác (được cấu hình trên Dify) để trả lời tin cậy hơn.
* **Giao diện thân thiện:** Thiết kế màu sắc chuẩn y tế, dễ sử dụng trên cả máy tính và điện thoại.

## 🛠️ Công nghệ sử dụng

* **Core AI Engine:** [Dify.ai](https://dify.ai/) (Quản lý luồng hội thoại, Prompt Engineering, Knowledge Base).
* **Model:** Google Gemini 1.5 Flash (thông qua Dify).
* **Backend:** Python, Flask Framework.
* **Frontend:** HTML5, CSS3 (Nhúng Dify Chatbot thông qua Iframe).

## 📂 Cấu trúc dự án

<img width="328" height="152" alt="image" src="https://github.com/user-attachments/assets/3456ede7-6d5c-4c49-b725-456206c92e4a" />


## Giao diện 
<img width="1917" height="1031" alt="image" src="https://github.com/user-attachments/assets/52ea95b3-d684-4a47-881b-a398fb667255" />

## Code Nhúng vào website

<img width="572" height="116" alt="image" src="https://github.com/user-attachments/assets/98f0d546-6e1b-4c25-92a9-eb5ce3b0781a" />

## Demo chạy thử 
- Clone repo về máy

- Chạy file `app.py`:
```bash
python app.py
```

- Truy cập: `http://127.0.0.1:5000` (mặc định) để sử dụng Chatbot.

