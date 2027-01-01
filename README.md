# PvPGN Server Mod

![Base](https://img.shields.io/badge/PvPGN-1.99.7.2.1--PRO-blue)
![Platform](https://img.shields.io/badge/Windows-Win32-lightgrey)
![Games](https://img.shields.io/badge/Game-Warcraft%20III%20%2B%20Diablo%20II-orange)

Bản PvPGN tùy biến để chạy **Warcraft III** và **Diablo II** trên cùng một máy
chủ. Tài liệu này liệt kê những gì khác so với PvPGN gốc
([pvpgn/pvpgn-server](https://github.com/pvpgn/pvpgn-server)), đối chiếu trực
tiếp với mã nguồn. Mốc gốc khớp nhất là commit `eb32a73` (05/2020).

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Gói tin BNCS tùy chỉnh](#2-gói-tin-bncs-tùy-chỉnh)
3. [Warcraft III](#3-warcraft-iii)
4. [Diablo II](#4-diablo-ii)
5. [Build trên Windows](#5-build-trên-windows)
6. [Thay đổi theo file](#6-thay-đổi-theo-file)
7. [Vấn đề đã biết](#7-vấn-đề-đã-biết)

---

## 1. Tổng quan

```mermaid
flowchart LR
    W3["Client Warcraft III<br/>(GProxy)"] --> BNETD["bnetd :6112"]
    D2["Client Diablo II"] --> BNETD
    D2 --> D2CS["d2cs :6113"]
    D2CS --> BNETD
    D2GS["D2GS<br/>(GS1, GS2, ...)"] --> D2CS
    D2GS --> D2DBS["d2dbs :6114"]
    D2GS --> D2FS["D2FileServer :6115<br/>(chạy trong d2dbs)"]
```

| Tiến trình | Cổng mặc định | Vai trò |
|---|---|---|
| `bnetd` | 6112 | Đăng nhập, chat, danh sách phòng, rank |
| `d2cs` | 6113 | Nhân vật và phòng Diablo II |
| `d2dbs` | 6114 | Lưu dữ liệu nhân vật Diablo II |
| D2FileServer | cổng `d2dbs` + 1 | Lưu và nạp file mở rộng cho D2GS |

---

## 2. Gói tin BNCS tùy chỉnh

Bảy gói mới dùng dải mã `0xF0FF` đến `0xF6FF` (byte đầu `FF`, byte sau `F0` đến
`F6`, rồi 2 byte độ dài). Số nhiều byte theo thứ tự little-endian, chuỗi kết
thúc bằng NUL.

| Mã | Tên | Chiều | Nội dung sau header |
|---|---|---|---|
| `0xf0ff` | `SERVER_GAME_HOST_INFO` | S → C | Danh sách phòng War3 |
| `0xf1ff` | `CLIENT_CUSTOM_WAR3_VERSION` | C → S | `version`, `gameversion`, `checksum` |
| `0xf2ff` | `CLIENT_REQUEST_GAME_LIST` | C → S | Không có |
| `0xf3ff` | `CLIENT_REQUEST_RANK_UPDATE` | C → S | Thời lượng trận và danh sách người chơi |
| `0xf4ff` | `SERVER_GAME_STATE_UPDATE` | S → C | Trạng thái của một phòng |
| `0xf5ff` | `CLIENT_CHANGE_PASSWORD` | C → S | Tên tài khoản và mật khẩu mới |
| `0xf6ff` | `SERVER_CHANGE_PASSWORD_RESULT` | S → C | Mã kết quả và thông báo |

- Gói C → S chỉ được xử lý khi kết nối **đã đăng nhập** (`bnet_htable_log[]`).
- Handler nằm trong `bnetd/handle_bnet.cpp`.
- Define nằm trong `common/bnet_protocol.h` (chiều C → S) và
  `common/anongame_protocol.h` (chiều S → C).

---

## 3. Warcraft III

### 3.1. Danh sách phòng theo thời gian thực

Server tự đẩy thông tin phòng xuống client, không cần client hỏi liên tục.

| Sự kiện | Gói gửi đi |
|---|---|
| Tạo phòng, hủy phòng, bắt đầu trận | `0xf0ff` (toàn bộ danh sách) |
| Người chơi vào, ra, đổi trạng thái | `0xf4ff` (chỉ phòng đó) |
| Client gửi `0xf2ff` | `0xf0ff` cho riêng client đó |

> [!NOTE]
> Hai gói này chỉ chứa phòng War3 và chỉ được đẩy tới client War3. Client
> Diablo II và kết nối `d2cs` không nhận.

**Gói `0xf0ff`:** `uint32 total_games`, sau đó là từng phòng, mỗi phòng 542 byte.

| Offset | Kích thước | Trường | Ghi chú |
|---:|---:|---|---|
| 0 | 4 | `game_id` | |
| 4 | 32 | `host_name` | `?` nếu không có |
| 36 | 32 | `owner_host_name` | Chỉ có khi host gửi stat string mở rộng |
| 68 | 32 | `game_name` | |
| 100 | 32 | `game_password` | |
| 132 | 64 | `map_name` | |
| 196 | 32 | `IP_Port_Host` | Dạng `IP:Port` |
| 228 | 32 | `IP_Port_Owner` | Hiện luôn để trống |
| 260 | 16 | `version` | |
| 276 | 1 | `current_players` | |
| 277 | 1 | `max_players` | Lấy từ stat string mở rộng, nếu không có thì `0` |
| 278 | 1 | `game_status` | 0 started, 1 full, 2 open, 3 loaded, 4 done |
| 279 | 4 | `elapsed_time` | Giây kể từ lúc bắt đầu trận |
| 283 | 1 | `slots_total` | |
| 284 | 2 | `stat_string_len` | |
| 286 | 256 | `stat_string` | Chuỗi game info gốc, chưa giải mã |

**Gói `0xf4ff`:** `game_id` (4), `current_players` (1), `game_status` (1),
`elapsed_time` (4).

**Stat string mở rộng:** để có `owner_host_name` và `max_players`, host nối
thêm vào sau 20 byte SHA1 của stat string (trước khi mã hóa):

```text
[ownerHostName\0][maxPlayers: 1 byte]
```

**Không lọc theo phiên bản:** danh sách phòng chuẩn của Battle.net cũng đã bỏ
bộ lọc `versionTag`, nên các phiên bản War3 khác nhau đều thấy phòng của nhau.

### 3.2. Đổi phiên bản War3 khi đang đăng nhập

Client gửi `0xf1ff` với ba số `uint32`: `version`, `gameversion`, `checksum`.
Server cập nhật kết nối và tra lại `VersionCheck` để đổi `version_tag`, không
cần kết nối lại. Nếu không khớp phiên bản nào và `allow_unknown_version` đang
bật, thông tin kiểm tra phiên bản được xóa. Server không gửi phản hồi.

### 3.3. Hệ thống rank và level

Dữ liệu rank lưu thành file JSON riêng cho từng người, không dùng MySQL:

```text
var\rankdata\<username>.json
```

```json
{"username":"ten","exp":1300,"games":3,"level":5,"rank":"Peasant","last_update":1767000000}
```

**Gói `0xf3ff`:** `uint32 gameDurationSecs`, `uint32 playerCount` (1 đến 24),
sau đó là `playerCount` tên tài khoản.

**Điều kiện cộng điểm**

| Điều kiện | Nếu không đạt |
|---|---|
| Trận dài ít nhất 600 giây | Bỏ qua cả gói |
| Tên là tài khoản có thật | Bỏ qua tên đó |
| Lần cộng trước của người đó cách ít nhất bằng thời lượng trận (cho lệch 60 giây) | Bỏ qua tên đó |

**Công thức EXP:** `100 + số phút × 10`, tối đa 5.000 mỗi trận.

| Thời lượng | 10 phút | 30 phút | 1 giờ | 2 giờ | Từ 490 phút |
|---|---:|---:|---:|---:|---:|
| EXP | 200 | 400 | 700 | 1.300 | 5.000 |

**100 level, 10 bậc:** lên level `L` tốn thêm `15 × L²` EXP, đạt level 100 cần
tổng cộng **5.075.235** EXP.

| Bậc | Level | Tên | Tổng EXP để vào bậc |
|---:|:---:|---|---:|
| 1 | 1 – 10 | Peasant | 0 |
| 2 | 11 – 20 | Footman | 7.575 |
| 3 | 21 – 30 | Knight | 49.650 |
| 4 | 31 – 40 | Paladin | 156.225 |
| 5 | 41 – 50 | Champion | 357.300 |
| 6 | 51 – 60 | Warlord | 682.875 |
| 7 | 61 – 70 | Archmage | 1.162.950 |
| 8 | 71 – 80 | General | 1.827.525 |
| 9 | 81 – 90 | Overlord | 2.706.600 |
| 10 | 91 – 100 | Legend | 3.830.175 |

Người chơi đang online nhận tin nhắn riêng:

```text
[Rank] +550 EXP | Total: 1300 | Level: 5 (Peasant) | Games: 3
```

### 3.4. Đổi mật khẩu qua gói tin

Tương đương lệnh `/chpass <username> <newpass>`, dùng cho nút đổi mật khẩu trên
giao diện client.

```text
0xf5ff  C → S   [username\0][mật khẩu mới\0]
0xf6ff  S → C   [result_code: 1 byte][message\0]
```

| `result_code` | Ý nghĩa |
|:---:|---|
| 0 | Thành công |
| 1 | Không có quyền đổi mật khẩu này |
| 2 | Tài khoản không tồn tại (chỉ admin nhận được mã này) |
| 3 | Mật khẩu rỗng |
| 4 | Mật khẩu quá dài (đúng 13 ký tự) |
| 5 | Không ghi được vào tài khoản |

- Tự đổi cho mình được phép, trừ khi tài khoản bị khóa đổi mật khẩu. Đổi cho
  người khác cần quyền `/admin-chpass`.
- Không yêu cầu mật khẩu cũ.
- Mật khẩu tối đa **12 ký tự**. Client phải tự chặn: từ 14 ký tự trở lên server
  coi là gói hỏng và **ngắt kết nối**.

> [!WARNING]
> Mật khẩu mới đi qua mạng ở dạng **plaintext**, giống lệnh `/chpass`. Ai nghe
> lén được kết nối sẽ đọc được. Server chuyển về chữ thường và băm trước khi
> lưu.

> [!IMPORTANT]
> Gói này chỉ đổi `passhash1`, không đổi `salt`/`verifier` của SRP3. Client War3
> đăng nhập bằng SRP3 chuẩn vẫn dùng mật khẩu cũ.

---

## 4. Diablo II

### 4.1. Tách riêng khỏi Warcraft III

Các gói đẩy danh sách phòng (`0xf0ff`, `0xf4ff`) chỉ dành cho War3. Phòng
Diablo II đi theo luồng chuẩn của PvPGN, nên tạo phòng D2 không còn làm sập
`bnetd`.

### 4.2. Chọn game server GS1, GS2, ...

*Chuyển từ PvPGN bản mới.* Người chơi ghi tên server ở **đầu** ô mô tả phòng
(Game Description) khi tạo game:

```text
GS1
gs2 baal run
D2GS3
```

Số là vị trí trong `gameservlist` của `d2cs.conf`, tính từ 1:

```text
gameservlist = <IP-GS1>,<IP-GS2>,<IP-GS3>
```

- Không ghi gì, hoặc ghi số không tồn tại: chọn server ít tải nhất.
- Server được chọn đang đầy hoặc mất kết nối: cũng chuyển sang server ít tải
  nhất, và `d2cs` ghi log.

> [!IMPORTANT]
> `d2cs` nhận diện game server theo IP, nên mỗi GS phải có **IP khác nhau**.
> Khai báo đủ các IP trong `gameservlist` của cả `d2cs.conf` và `d2dbs.conf`.

### 4.3. D2FileServer

Dịch vụ lưu file chạy kèm trong `d2dbs`, không cần cấu hình riêng.

| Mục | Giá trị |
|---|---|
| Cổng | Cổng `d2dbs` + 1 (mặc định 6115) |
| Cho phép kết nối | Chỉ IP có trong `gameservlist` của `d2dbs.conf` |
| Thư mục | `d2fs\` nằm cùng cấp với `charsavedir` (mặc định `var\d2fs\`) |
| Firewall | Tự mở cổng khi chạy, tự xóa luật khi tắt |
| Kích thước gói tối đa | 8 MB |

| Loại dữ liệu | Lưu | Nạp | Đường dẫn trong `d2fs\` |
|---|:---:|:---:|---|
| Nhân vật | `0x01` | `0x02` | `charsave\<acc>\<chr>.d2s` |
| Rương (stash) | `0x03` | `0x04` | `charstash\<acc>\<chr>.stash` |
| Cube | `0x05` | `0x06` | `charcube\<acc>\<chr>.cube` |
| Dữ liệu phụ | `0x07` | `0x08` | `charsave_ex\<acc>\<chr>.ex` |

**Giao thức TCP:** `size` là độ dài cả gói, tính luôn header.

```text
Header   [uint32 size][uint8 cmd][3 byte đệm]
Yêu cầu  [uint8 acc_len][uint8 chr_len][acc][chr]
         khi lưu thêm: [uint32 datalen][data]
Trả lời  cmd = 0x80
         [uint8 orig_cmd][uint8 result][2 byte đệm][uint32 datalen][data]
result   0 = OK, 1 = không tìm thấy, 2 = lỗi
```

Tên tài khoản tối đa 31 ký tự, tên nhân vật tối đa 15 ký tự. Tên được chuyển về
chữ thường, ký tự ngoài chữ, số, `-`, `_` bị đổi thành `_`.

### 4.4. Thay đổi khác

| Thay đổi | Trước | Sau |
|---|---:|---:|
| Bộ đệm mỗi kết nối D2GS của `d2dbs` (đọc và ghi) | 20 KB | 10 MB |
| Gói tối đa giữa `d2dbs` và D2GS | 5 KB | 5 MB |
| Gói tối đa chung (`MAX_PACKET_SIZE`) | 3.072 byte | 65.535 byte |

**Đã vá theo PvPGN bản mới**

- `d2cs`: không còn đọc tràn bộ nhớ khi client xin bảng ladder loại không hợp lệ.
- `d2dbs`: từ chối tên tài khoản hoặc nhân vật chứa ký tự đường dẫn khi lưu và
  nạp file.

### 4.5. Class Warlock

Warlock là class thứ 8 của D2VN, 7 class cũ giữ nguyên. Client và D2GS cũng phải
dùng bản có Warlock.

| Mục | Giá trị |
|---|---|
| Số class của Warlock | `7` (Amazon là `0`) |
| Số class lớn nhất `d2cs` nhận (`D2CHAR_MAX_CLASS`) | `7`, trước đây `6` |
| Mã class trong thông tin nhân vật (`D2CHAR_INFO_CLASS_WARLOCK`) | `0x08` |
| Khóa mới trong `d2cs.conf` | `newbiefile_warlock` |

```ini
newbiefile_warlock		=	files\newbie.save
```

- Không có khóa này thì `d2cs` dùng file mẫu của `newbiefile_sorceress`.
- Warlock Expansion có trong bảng xếp hạng chung (thường và Hardcore), chưa có
  bảng riêng theo class.

---

## 5. Build trên Windows

**Cần có:** Visual Studio 2026 (C++), CMake 4.2.1 trở lên. Thư viện MySQL,
zlib, curl đã kèm trong `include\`.

Chạy tại thư mục gốc của repo:

```bat
setup.bat
cmake --build build --config Release
```

`setup.bat` tạo project Win32 trong `build\`, bật MySQL và giao diện Win32.

> [!NOTE]
> Hiện chỉ build được trên Windows. Mã tùy chỉnh trong `bnetd` gọi thẳng API
> Windows.

---

## 6. Thay đổi theo file

| File (trong `source/src/`) | Thay đổi |
|---|---|
| `common/bnet_protocol.h` | Struct và define cho gói C → S, mã class Warlock |
| `common/d2cs_d2dbs_ladder.h` | Số class Warlock cho bảng xếp hạng |
| `common/anongame_protocol.h` | Struct và define cho gói S → C |
| `common/packet.h`, `packet.cpp` | Khai báo gói mới |
| `common/field_sizes.h` | Tăng `MAX_PACKET_SIZE` |
| `bnetd/handle_bnet.cpp` | Handler gói mới, rank, đổi mật khẩu, bỏ lọc phiên bản |
| `bnetd/game.cpp`, `game.h` | Đẩy danh sách phòng, thêm `hostName`, `owner_name`, `maxplayersmap` |
| `bnetd/game_conv.cpp` | Đọc stat string mở rộng |
| `bnetd/character.cpp`, `character.h` | Class Warlock |
| `d2cs/d2charfile.cpp`, `.h`, `prefs.cpp`, `.h` | Tạo nhân vật Warlock, khóa `newbiefile_warlock` |
| `d2cs/d2gs.cpp`, `d2gs.h`, `handle_d2cs.cpp` | Chọn game server theo mô tả phòng |
| `d2cs/d2ladder.cpp` | Vá đọc tràn ladder, cờ class cho Warlock |
| `d2dbs/d2ladder.cpp` | Đưa Warlock vào bảng xếp hạng chung |
| `d2dbs/d2fs_server.cpp`, `.h` | D2FileServer (mới hoàn toàn) |
| `d2dbs/dbserver.cpp`, `.h`, `setup.h` | Khởi động D2FileServer, bộ đệm lớn |
| `d2dbs/dbspacket.cpp`, `.h` | Kiểm tra tên file, xử lý gói lớn |
| `d2dbs/prefs.cpp`, `.h` | Thêm khóa `charstashdir` (chưa được dùng) |

Ngoài `source/src/`, hai file `source/conf/d2cs.conf.in` và `d2cs.conf.win32`
có thêm dòng `newbiefile_warlock`.

Phía client, GProxy xử lý các gói trên trong mã nguồn của GProxy
(`bnetprotocol.cpp`, `bnet.cpp`), không nằm trong repo này.

---

## 7. Vấn đề đã biết

| Vấn đề | Ảnh hưởng |
|---|---|
| Gói `0xf6ff` được gửi với mã gói sai và thừa 1 byte trước `result_code` | Client không nhận được kết quả đổi mật khẩu. Mật khẩu vẫn đổi đúng |
| Gói `0xf0ff` chỉ chứa đủ 120 phòng | Nhiều hơn thì phòng cuối bị cắt. Client nên đọc theo số byte còn lại, không chỉ theo `total_games` |
| Warlock chưa có bảng xếp hạng riêng theo class | Warlock chỉ nằm trong bảng chung |
| Thư mục `var\` phải có sẵn | Thiếu thì không ghi được file rank |
| D2FileServer mở cổng trên firewall cho mọi IP, việc lọc IP do chương trình làm | Cần chạy với quyền quản trị để mở được cổng |
