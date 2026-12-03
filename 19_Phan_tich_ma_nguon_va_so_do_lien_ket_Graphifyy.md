# DCAD-STD-19 — Phân tích mã nguồn và sơ đồ liên kết bằng Graphifyy

**Mã quy ước:** 19  
**Phiên bản:** 1.1  
**Ngày cập nhật:** 03/12/2026  
**Mức áp dụng:** Bắt buộc khi AI khảo sát, thiết kế, viết, sửa hoặc rà soát mã nguồn DCAD, theo STD-18.  
**Trạng thái triển khai:** Kho nguồn DCAD và baseline đã xác minh (GR01 PASS); cài đặt offline, phân tích và QA thực tế GR02–GR08 chưa xác minh.  
**Lưu ý:** Đây là STD-19 mới; nội dung bản quyền STD-19 cũ đã rút, không khôi phục.

## 1. Mục đích và giới hạn

Dùng công cụ thực tế Graphifyy để lập đồ thị cấu trúc và quan hệ, truy vết luồng xử lý, xác định tác động trước/sau thay đổi và hỗ trợ lập ma trận QA. Không thay việc đọc source, kiểm tra diff, Build/Load/Runtime và xác nhận nghiệp vụ. Không dùng Graphify làm chứng cứ duy nhất về bảo mật, hành vi runtime hoặc kết luận không có phụ thuộc.

## 2. Nguồn chính thức và lưu trữ GitHub

- Upstream: https://github.com/Graphify-Labs/graphify ; package https://pypi.org/project/graphifyy/ ; lệnh CLI `graphify`. Giấy phép Apache-2.0; giữ LICENSE, LICENSE-MIT và NOTICE theo cây nguồn đã xác minh, ghi rõ thay đổi khi phân phối.
- Baseline nghiên cứu được chọn: tag [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125), commit `9d5aaf128f36a4b58fdff617434b3fb114dbbd19` (phát hành 02/12/2026). [Snapshot nguồn](https://github.com/Graphify-Labs/graphify/tree/9d5aaf128f36a4b58fdff617434b3fb114dbbd19).
- **Kho nguồn sử dụng của DCAD:** [Tidi6969/graphify](https://github.com/Tidi6969/graphify), fork trực tiếp của upstream, đã xác minh ngày 03/12/2026. [Nhánh baseline DCAD-v0.9.125](https://github.com/Tidi6969/graphify/tree/DCAD-v0.9.125); [commit cố định](https://github.com/Tidi6969/graphify/tree/9d5aaf128f36a4b58fdff617434b3fb114dbbd19). Nhánh `v8` và nhánh baseline cùng trỏ đến commit trên lúc kiểm tra; Git tree SHA `5b8c5b6f2c754ca3d901c2e18f96f128df775e08` giống hoàn toàn upstream tag v0.9.125 (1.385 blob/file được ghi nhận từ cây upstream, gồm source, tests, cấu hình, tài liệu, skill, tài nguyên). Đã đọc LICENSE, LICENSE-MIT, NOTICE, pyproject.toml và uv.lock trong fork; package metadata xác nhận version 0.9.125. Không suy rộng thành đã sao lưu mọi nhánh, tag, release asset, LFS object hoặc wheel; tag v0.9.125 trên fork chưa truy được tại thời điểm kiểm tra.
- Khi AI có quyền truy cập GitHub, ưu tiên tải source từ commit cố định của kho DCAD (không tự lấy HEAD upstream, không dùng nhánh đang sync làm baseline); [ZIP snapshot nguồn](https://github.com/Tidi6969/graphify/archive/9d5aaf128f36a4b58fdff617434b3fb114dbbd19.zip) là bản mã nguồn, không phải bộ cài offline. Khi dùng Git, `git clone --branch DCAD-v0.9.125 https://github.com/Tidi6969/graphify.git` rồi kiểm `git rev-parse HEAD` và `git rev-parse HEAD^{tree}` đúng giá trị trên; nếu lệch thì dừng và checkout commit pin. Không tự ghi đè hoặc sync nhánh baseline.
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

### 3.1. Chuẩn bị môi trường offline từ kho DCAD

Phương án chuẩn đề xuất Windows x64, Python 3.12 x64 (upstream hỗ trợ >=3.11.5,<3.15); môi trường độc lập với CAD, chỉ sử dụng extra `sql` cho parser SQL và dependency bắt buộc, không cài `all`, không thêm backend AI mạng. Bản Python patch, uv, pip, build backend và wheel thực tế phải được ghi lại. Root phát triển đề xuất `D:\000\Dependencies\Graphifyy\0.9.125\`; không thay cấu trúc DProgram runtime.

1. Máy chuẩn bị có mạng: clone đúng nhánh DCAD và kiểm commit/tree như mục 2. Tạo thư mục wheelhouse mới ngoài cây nguồn; lưu Python installer x64 từ nhà phát hành chính thức, source snapshot, uv.lock và license. Xác minh nguồn, chữ ký/hash installer và các artifact tải về.
2. Từ repo đã xác minh, dùng uv export khóa runtime từ uv.lock (không dev, có extra sql). Dùng chính Python x64 dự kiến cho máy đích; ví dụ CMD sau khi có Python 3.12 và uv. Đường dẫn đích là ví dụ, phải tạo thư mục mới chưa có dữ liệu trước khi chạy:

```cmd
set "OUT=D:\000\Dependencies\Graphifyy\0.9.125"
mkdir "%OUT%\Wheelhouse"
uv export --locked --no-dev --extra sql --no-emit-project --format requirements-txt --output-file "%OUT%\requirements.lock.txt"
py -3.12 -m pip download --only-binary=:all: --require-hashes -r "%OUT%\requirements.lock.txt" -d "%OUT%\Wheelhouse"
uv build --wheel --out-dir "%OUT%\Wheelhouse"
```

Kiểm exit code từng lệnh; nếu thiếu wheel Windows, lock không hợp lệ hoặc build không thành công thì dừng, không tự bỏ khóa hash hoặc tải bản khác. Build trên máy chuẩn bị phải ghi phiên bản backend setuptools thực tế và hash wheel tạo từ commit pin; không khẳng định wheel tự build đồng nhất bit với wheel PyPI. Rà nội dung wheel, metadata version, license; lập manifest SHA-256 từng file (installer, requirements, source và wheel), lưu danh sách nguồn/phiên bản và giấy phép phụ thuộc. Có thể lưu bộ wheelhouse tại kho nội bộ hoặc artifact riêng có quyền phù hợp; không commit file bí mật.
3. Máy đích Windows sạch, ngắt mạng; kiểm lại SHA-256 từng file theo manifest, cài Python x64 đã lưu nếu chưa có, tạo venv mới. Ví dụ CMD (điều chỉnh đúng đường dẫn và tên wheel thực tế đã xác minh):

```cmd
set "OUT=D:\000\Dependencies\Graphifyy\0.9.125"
py -3.12 -m venv "%OUT%\venv"
"%OUT%\venv\Scripts\python.exe" -m pip install --no-index --find-links "%OUT%\Wheelhouse" --require-hashes -r "%OUT%\requirements.lock.txt"
"%OUT%\venv\Scripts\python.exe" -m pip install --no-index --no-deps "%OUT%\Wheelhouse\graphifyy-0.9.125-py3-none-any.whl"
"%OUT%\venv\Scripts\python.exe" -m pip check
"%OUT%\venv\Scripts\python.exe" -c "from importlib.metadata import version; print(version('graphifyy'))"
"%OUT%\venv\Scripts\graphify.exe" --help
```

Phải kiểm từng exit code, version đúng 0.9.125 và pip check không lỗi; chỉ chạy lệnh cài wheel khi tên/hash đúng với manifest. Nếu tên wheel khác thì dùng tên đã xác minh, không giả định artifact tồn tại.
4. Chạy `graphify extract . --code-only` bằng CLI từ venv, `GRAPHIFY_BACKEND=none`, trên fixture và source đã duyệt; kiểm graph, report, bằng chứng GR02–GR08. Mạng phải thực sự ngắt khi nghiệm thu offline. Không yêu cầu cài Skill nếu chỉ sử dụng CLI; không bật hook tự động. Nếu AI hiện tại không có môi trường Python/Graphify hoặc không có source thực tế, báo NotVerified và không giả lập kết quả graph.
5. Chỉ công bố bộ offline hoàn chỉnh sau khi lưu artifact thật, kiểm hash, cài không mạng và QA đạt. Các lệnh trên là quy trình tham chiếu chưa chạy trên Windows tại thời điểm cập nhật; không phải chứng cứ build/cài thành công.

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

**Trạng thái 03/12/2026:** GR01 PASS cho tính toàn vẹn cây mã nguồn pin, nguồn gốc và license (GitHub API: upstream tag và fork branch/commit cùng SHA commit và tree; LICENSE/NOTICE/pyproject/uv.lock đọc được). GR02–GR08 NotVerified: chưa tải bộ wheelhouse, chưa chạy Graphify hoặc Windows/CAD QA. Môi trường thực hiện cập nhật hiện không truy cập được PyPI (lỗi phân giải DNS), không có Graphifyy được cài sẵn; không có bằng chứng chạy thực tế. Cổng Graphify là evidence cho AI-14/15/17 và dùng chung ma trận STD-16; không thay Build/Load/Runtime. Nếu thiếu tool/source hoặc lỗi quét bắt buộc, ghi NotVerified/FAIL, không công bố đạt STD-19; được khảo sát thủ công và bàn giao nguồn chờ kiểm thử theo STD-18 với giới hạn rõ ràng. Nếu phát hiện thiếu quan hệ thì bổ sung xác minh source, không chỉnh graph để che lỗi.

## 8. Quan hệ với bộ quy ước

STD-18 quy định khi phải thực hiện; STD-01/17 quản lý baseline/version và GitHub; STD-16 quản lý QA; STD-03/04 quản lý đóng gói/build; STD-20/22 tiếp tục quản lý bảo mật/phát hành tương ứng. Không thay nội dung chuyên ngành và không làm tăng version add-in chỉ vì cập nhật quy ước này.
