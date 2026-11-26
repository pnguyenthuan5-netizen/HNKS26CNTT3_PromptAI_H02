# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 09
- **Họ tên:*Nguyễn Thuận Phát*
- **Lớp:*CNTT3*
- **Link repository Pha2:*https://github.com/pnguyenthuan5-netizen/HNKS26CNTT3_PromptAI_H02*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*Gemini*

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt chỗ workshop ra JSON

**KET QUA AI**

```text
[
  {
    "ma_lop": "NANGOM",
    "ngay_hoc": "2026-12-13",
    "nguoi_lon": 2,
    "tre_em": 1,
    "ca_hoc": "chieu",
    "ghi_chu": null
  },
  {
    "ma_lop": "BANXOAY",
    "ngay_hoc": "2027-01-10",
    "nguoi_lon": 3,
    "tre_em": 0,
    "ca_hoc": null,
    "ghi_chu": "1 người bị đau cổ tay"
  },
  {
    "ma_lop": "VEGOM",
    "ngay_hoc": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "ca_hoc": "sang",
    "ghi_chu": "1 bạn đi xe lăn"
  }
]
```

**Link trò chuyện:*https://share.gemini.google/CQneUuNuOjy0*

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Tiền người lớn: Nhóm có 5 người lớn.$$5 \times 550.000 = 2.750.000 \text{ đồng}$$Tiền trẻ em: Nhóm có 2 trẻ em trong độ tuổi từ 6 đến 12 tuổi (8 tuổi và 12 tuổi) được tính 70% giá người lớn; 1 bé 4 tuổi (dưới 6 tuổi) đi kèm được miễn phí.$$2 \times (550.000 \times 70\%) + (1 \times 0) = 2 \times 385.000 = 770.000 \text{ đồng}$$Tiền học (trước giảm giá): Cộng tiền người lớn và tiền trẻ em.$$2.750.000 + 770.000 = 3.520.000 \text{ đồng}$$Giảm giá nhóm: Vì nhóm có từ 5 người lớn trở lên nên được giảm 5% trên tổng tiền học.$$\text{Số tiền được giảm} = 3.520.000 \times 5\% = 176.000 \text{ đồng}$$$$\text{Tiền học sau giảm} = 3.520.000 - 176.000 = 3.344.000 \text{ đồng}$$Phí nung và giao: Nhóm cần nung và giao 4 sản phẩm (80.000 đồng/sản phẩm, không áp dụng giảm giá).$$4 \times 80.000 = 320.000 \text{ đồng}$$Tổng tiền: Cộng tiền học sau giảm với phí nung và giao.$$3.344.000 + 320.000 = 3.664.000 \text{ đồng}$$[RESULT: 3.664.000 đồng]
```

**Link trò chuyện:*https://share.gemini.google/jyEiJqZGiZHq*

### b) Kiểm tra kết quả AI

AI đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "hong_san_pham",
  "so_khach": 3,
  "so_san_pham_bi_hong": 5,
  "tom_tat": "Khách hàng 3 người khiếu nại 5 sản phẩm gốm bị nứt vỡ khi nhận hàng, yêu cầu giải quyết."
}
```

**Link trò chuyện:*https://share.gemini.google/fuBvPI4tXrUz*

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
Tiêu chí	Điểm	Minh chứng	Đề xuất sửa
Đúng thông tin (50%)	2,5 / 5,0	
Câu gốc: "Lớp vẽ gốm bên em 200k thôi nè, vui lắm luôn. Chị đổi trước 1 ngày thì free nha chị."


Lý do sai: Không có thông tin chuẩn hoặc câu hỏi gốc của khách để đối chiếu tính chính xác về giá và chính sách đổi lịch; ngoài ra còn thiếu thông tin chi tiết về quy định đổi lịch (số lần đổi, khung giờ áp dụng).

"Dạ lớp vẽ gốm bên em có mức học phí là 200.000đ/buổi. Về chính sách đổi lịch, anh/chị vui lòng báo trước ít nhất 24 giờ để được hỗ trợ đổi lịch miễn phí theo quy định hiện hành của lớp ạ."
Đầy đủ (30%)	0,0 / 3,0	
Câu gốc: "Hi chị ơi! Lớp vẽ gốm bên em 200k thôi nè, vui lắm luôn. Chị đổi trước 1 ngày thì free nha chị. Có gì chị nhắn em nha!"


Lý do sai: Không có nội dung câu hỏi của khách hàng nên không thể xác nhận đã trả lời đủ hai câu hỏi; đồng thời hoàn toàn thiếu lời mời khách cung cấp ngày học, ca học và số lượng người tham gia để đặt chỗ.

"Anh/chị vui lòng cho em xin thông tin ngày học, ca học mong muốn và số lượng người tham gia để bên em kiểm tra chỗ trống và hỗ trợ đặt lịch cho mình nhé ạ."
Giọng điệu (20%)	0,5 / 2,0	
Câu gốc: "Hi chị ơi! ... 200k thôi nè, vui lắm luôn. ... free nha chị. Có gì chị nhắn em nha!"


Lý do sai: Sử dụng nhiều từ ngữ suồng sã, thiếu tính trang trọng trong giao tiếp dịch vụ khách hàng như "Hi", "thôi nè", "vui lắm luôn", "free", "nha".

"Dạ em chào anh/chị! Lớp vẽ gốm bên em có mức học phí 200.000đ và hỗ trợ đổi lịch miễn phí khi báo trước 1 ngày ạ. Anh/chị cần hỗ trợ thêm thông tin gì cứ phản hồi lại cho em nhé ạ."
Tổng điểm	3,0 / 10	—
```

**Link trò chuyện:*https://share.gemini.google/8Qk7qJXk7biB*
