# DCAD-STD-19 — Phân tích mã nguồn và sơ đồ liên kết bằng Graphifyy

**Mã quy ước:** 19  
**Phiên bản:** 1.0  
**Ngày cập nhật:** 03/12/2026  
**Mức áp dụng:** Bắt buộc khi AI khảo sát, thiết kế, viết, sửa hoặc rà soát mã nguồn DCAD, theo STD-18.  
**Trạng thái triển khai:** Quy định quy trình; lưu trữ upstream trong tài khoản DCAD, cài đặt offline và QA trên CAD chưa được xác nhận.  
**Lưu ý:** Đây là STD-19 mới; nội dung bản quyền STD-19 cũ đã rút, không khôi phục.

## 1. Mục đích và giới hạn

Dùng công cụ thực tế Graphifyy để lập đồ thị cấu trúc và quan hệ, truy vết luồng xử lý, xác định tác động trước/sau thay đổi và hỗ trợ lập ma trận QA. Không thay việc đọc source, kiểm tra diff, Build/Load/Runtime và xác nhận nghiệp vụ. Không dùng Graphify làm chứng cứ duy nhất về bảo mật, hành vi runtime hoặc kết luận không có phụ thuộc.

## 2. Nguồn chính thức và lưu trữ GitHub

- Upstream: https://github.com/Graphify-Labs/graphify ; package https://pypi.org/project/graphifyy/ ; lệnh CLI `graphify`. Giấy phép Apache-2.0; giữ LICENSE, NOTICE nếu có, ghi rõ thay đổi khi phân phối.
- Baseline nghiên cứu được chọn: tag [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125), commit `9d5aaf128f36a4b58fdff617434b3fb114dbbd19` (phát hành 02/12/2026). [Snapshot nguồn](https://github.com/Graphify-Labs/graphify/tree/9d5aaf128f36a4b58fdff617434b3fb114dbbd19).
- Lưu toàn bộ upstream bằng fork trong tài khoản Tidi6969 (đề xuất tên `graphify`), giữ lịch sử, source, tests, cấu hình, tài liệu, skill và tài nguyên; pin commit/tag được duyệt. Tạo fork tại https://github.com/Graphify-Labs/graphify/fork . **Trạng thái: Pending — chưa xác minh fork đã tồn tại.** URL upstream không phải bản sao thuộc DCAD.
- Không tự sửa upstream hoặc tự cập nhật phiên bản. Khi cần thay đổi, tách nhánh DCAD, lưu diff, commit, lý do và QA; nâng baseline sau kiểm chứng. Không nhúng source công cụ vào từng ZIP add-in.
- Fork upstream là kho source, không đồng nghĩa đã lưu tất cả Python, wheel/dependency, runtime hoặc artifact release. Chuẩn bị riêng bộ offline theo OS/Python/architecture, khóa phiên bản, nguồn gốc, SHA-256 và giấy phép; thử cài không mạng trước khi gọi bộ offline hoàn chỉnh.

## 3. Phương thức chạy

Ưu tiên local code-only, không cần AI backend. Ví dụ lệnh Windows CMD tham chiếu upstream v0.9.125, sau khi cài môi trường phiên bản đã pin:

```cmd
set "GRAPHIFY_BACKEND=none"
graphify extract . --code-only
graphify query "customer license release"
graphify path A B
graphify explain A
```

A/B là tên node thực tế; chạy từ thư mục nguồn cần phân tích. Kiểm tra `graphify --help` và help của subcommand tại phiên bản đã khóa. Có thể dùng `graphify install --platform codex` để cài Skill, nhưng CLI độc lập là phương thức chuẩn; không yêu cầu Cloud hoặc AI IDE để phân tích code. Cài phiên bản tham chiếu có thể dùng `uv tool install graphifyy==0.9.125` khi được phép tải mạng; không coi đây là cài offline. Không tự chạy hook cài đặt hoặc gửi source ra ngoài.

## 4. Phạm vi đồ thị

- Mỗi module: đúng source baseline, cấu hình build, project, file code, API nội bộ và liên kết phụ thuộc trực tiếp. Hệ thống TidiDcad: thêm đồ thị tổng thể cho quản lý công cụ, khách hàng, tài khoản/khóa, ký duyệt, phát hành, Gate, license và add-in.
- Nhận diện hàm, lớp, include/import, caller/callee và module theo dữ liệu có thể trích xuất. Đối chiếu thủ công callback/ObjectARX command registry, macro, function pointer, dynamic dispatch, SDK/host, IPC, file path, cấu hình, SQLite/schema/SQL, XData/XRecord, UI event và liên kết đa repo khi công cụ không nhận diện đủ. Với header C/C++ xác minh parser phù hợp.
- Ghi danh sách file đã quét/bỏ qua, parser lỗi và phạm vi target. Không đưa SDK, thư viện bên thứ ba, output build, cache, graph cũ, dữ liệu khách hàng, license, private key, credential, token, file máy thật hoặc dữ liệu nhạy cảm vào corpus. Dùng `.graphifyignore` và kiểm tra danh sách skip; không mặc định bỏ qua source nghiệp vụ.
- Tài liệu hoặc dữ liệu không được code-only phân tích phải đọc trực tiếp hoặc dùng phương án local được duyệt riêng; không bật semantic backend mạng mặc định. Không ghi secret vào graph, report hoặc log.

## 5. Quy trình bắt buộc tích hợp STD-18

| Giai đoạn | Việc phải làm | Bằng chứng |
|---|---|---|
| Trước sửa (AI-14) | Đọc đúng baseline; tạo graph hoặc xác minh graph còn khớp source; truy vấn các thành phần trực tiếp và gián tiếp liên quan; mở source xác minh đường dẫn dữ liệu/điều khiển | Commit/hash nguồn, phiên bản công cụ, phạm vi, graph baseline, danh sách tác động và điểm mù |
| Chọn phương án | Chốt mục tiêu, bất biến, phần không sửa, phụ thuộc, ca lỗi/biên/hồi quy | Dùng cùng evidence AI-14/16, không lập QA trùng |
| Sau sửa (AI-15/17) | Tạo lại graph từ nguồn cuối; đối chiếu node/edge thay đổi, file diff, hợp đồng và luồng nghiệp vụ; kiểm tra liên kết mất/thêm ngoài phạm vi | Graph final, thay đổi có lý do và kết quả review |
| QA và bàn giao (AI-16/18) | Kiểm thử độc lập theo STD-16; nếu sửa tiếp thì tái tạo/kiểm lại graph và ca thử bị ảnh hưởng trên nguồn cuối | Expected/actual, log, PASS/FAIL/NotVerified, nguồn cuối và link evidence |

Không cần quét lại toàn bộ nếu graph baseline được chứng minh còn khớp source và cấu hình; khi phân tích nhiều module phải xác minh đúng phiên bản từng module. Có thể dùng cập nhật gia tăng theo CLI đã kiểm chứng, nhưng nếu nghi graph stale/mất liên kết phải quét lại sạch. Khi chỉ hỏi đáp không dựa vào source, sửa tài liệu thuần túy hoặc lưu nguyên artifact không thay code, ghi N/A có lý do. Không tự sửa chức năng ngoài phạm vi.

## 6. Kết quả và lưu trữ

- Output chuẩn: `graphify-out/graph.json` (dữ liệu graph), `graph.html` (sơ đồ tương tác), `GRAPH_REPORT.md` (báo cáo). Kiểm tra output thực sự sinh ra; không tạo file giả nếu chế độ chạy không sinh đủ.
- Lưu baseline/final và báo cáo tác động trong hồ sơ QA development, gắn module, version, source commit/SHA-256, tool version/commit, tham số, ignore, thời điểm, host và trạng thái. So sánh theo định danh ổn định (file/symbol/relation), không dựa riêng vào ID hoặc vị trí bố cục graph.
- Graph thuộc source nội bộ: chỉ lưu cùng repo được phép truy cập, đã rà dữ liệu nhạy cảm; không công khai graph DCAD hoặc đưa vào DProgram/DData/DUser/Dicon/Dhelp runtime của khách hàng. Nếu chưa có quyền lưu an toàn thì báo NotVerified và giữ evidence local.
- Mỗi liên kết phân biệt `EXTRACTED` (trích xuất), `INFERRED` (suy luận); nếu chưa kiểm tra source/runtime thì không tự nâng mức tin cậy. Ghi rõ quan hệ kiểm tra thủ công, quan hệ chưa xác định và giới hạn bao phủ.

## 7. QA nghiệm thu công cụ trước khi chuẩn hóa triển khai

| ID | Kiểm thử | Điều kiện đạt |
|---|---|---|
| GR01 | Nguồn/phiên bản/giấy phép | Fork/snapshot đầy đủ, commit pin đúng, hash và license rõ |
| GR02 | Cài/chạy offline | Môi trường Windows sạch, đủ dependency, không kết nối mạng, code-only sinh graph thật |
| GR03 | C++/C#/ObjectARX | Fixture có include/call/callback/macro, so expected/actual; quan hệ thiếu được ghi và có phương pháp đối chiếu |
| GR04 | Dữ liệu/đa module | Kiểm tra SQL, config, file path và liên kết liên module; điểm mù có bằng chứng bổ sung |
| GR05 | Phát hiện thay đổi | Fixture thêm/xóa/đổi một quan hệ thật; graph trước/sau phản ánh đúng hoặc ghi giới hạn; không dùng A=A làm test duy nhất |
| GR06 | Ignore và bảo mật | Dữ liệu nhạy cảm giả lập không lọt graph/report/log; backend mạng tắt |
| GR07 | Khả năng tái lập | Cùng nguồn/cấu hình cho quan hệ tương đương, source đổi phải phát hiện stale và cập nhật |
| GR08 | Thử trên DCAD | Một add-in C++ và một module TidiDcad đại diện, đối chiếu source/QA thực tế trước khi công bố hỗ trợ đầy đủ |

Trạng thái tại ngày ban hành: GR01–GR08 chưa nghiệm thu, NotVerified (chưa cài/chạy thực tế). Cổng Graphify là evidence cho AI-14/15/17 và dùng chung ma trận STD-16; không thay Build/Load/Runtime. Nếu thiếu tool/source hoặc lỗi quét bắt buộc, ghi NotVerified/FAIL, không công bố đạt STD-19; được khảo sát thủ công và bàn giao nguồn chờ kiểm thử theo STD-18 với giới hạn rõ ràng. Nếu phát hiện thiếu quan hệ thì bổ sung xác minh source, không chỉnh graph để che lỗi.

## 8. Quan hệ với bộ quy ước

STD-18 quy định khi phải thực hiện; STD-01/17 quản lý baseline/version và GitHub; STD-16 quản lý QA; STD-03/04 quản lý đóng gói/build; STD-20/22 tiếp tục quản lý bảo mật/phát hành tương ứng. Không thay nội dung chuyên ngành và không làm tăng version add-in chỉ vì cập nhật quy ước này.
