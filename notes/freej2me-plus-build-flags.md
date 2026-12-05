# freej2me-plus — ghi chú cờ build & runtime

> Bản dễ đọc. Mọi kết luận dưới đây bám vào source upstream
> `TASEmulators/freej2me-plus` @ `4666e8b6` (2026-12-04) và binary thực tế
> đang phát trên Game Nursery. Chỗ nào chưa đo trên máy sẽ ghi rõ **chưa đo**.

## TL;DR

1. **Đừng kỳ vọng cờ compiler tăng FPS.** Core C chỉ làm mỗi việc copy
   framebuffer; gần như toàn bộ CPU nằm trong JVM.
2. **Đổi Java class target từ 1.5 lên 8 để tránh tụt về class 49, nhưng đừng
   coi đó là tăng tốc.** Bản đang phát cho user là class 50; build mới bằng
   recipe hiện tại tụt về 49. Target 8 cho ra 52. Đo trên Brick: 49 và 52 boot
   như nhau (8,44 s vs 8,43 s) — lợi ích là độ "lành" của class file, không
   phải tốc độ.
3. **Không thêm `-march`, `-mcpu`, `-mfpu`, LTO hay `-ffast-math`.** Một file
   `.so` armhf phải chạy trên nhiều dòng SoC khác nhau; chỉnh theo một máy là
   ăn SIGILL trên máy khác, mà lợi ích gần như bằng 0.

## 1. Trong gói FreeJ2ME có gì

Gói chạy được là sự ghép của ba phần:

| Phần | Vai trò | Ai làm nặng |
|---|---|---|
| `freej2me_plus_libretro.so` | Core C: nhận lệnh RetroArch, chuyển frame 3 byte → XRGB, bơm qua pipe | Rất nhẹ |
| `freej2me_plus-lr.jar` | Toàn bộ giả lập MIDP/LCDUI/M3G/audio/decoder viết bằng Java | **Nặng nhất** |
| JRE Temurin 8 đã trim | Chạy jar ở trên | Nặng thứ hai |

Hệ quả: **cờ compiler C chỉ đụng vào phần nhẹ nhất**. Nếu muốn nhanh hơn thật
thì phải đụng vào Java (class version, JVM flag) hoặc vào option của core
(speedhack, log level), không phải `-O3` hay `-march`.

Bằng chứng:

- Core chỉ có 2 file C của dự án (`freej2me_libretro.c`, `bundled_jre.c`) cộng
  3 file libretro-common: `src/libretro/Makefile.common:1-13`.
- Đường nóng mỗi frame là vòng đổi pixel: `freej2me_libretro.c:1303-1324`.
- Core không đọc biến môi trường nào (`getenv`: 0 lần), chỉ tự dựng chuỗi lệnh
  `java -jar -Dfile.encoding=... freej2me_plus-lr.jar <w> <h>`:
  `freej2me_libretro.c:874-886`, tên jar hardcode ở `:41-45`.
- Upstream CI build core bằng `make` trơn, không cờ kiến trúc:
  `.github/workflows/libretro.yml:18`.
- Makefile chỉ có 4 nút: `platform`, `STATIC_LINKING`, `DEBUG`, `ARCHFLAGS`
  (`src/libretro/Makefile:1-15`, `:110-116`). Không có `OPTFLAGS`; truyền vào
  cũng bị bỏ qua.

## 2. Nên làm gì (theo thứ tự)

| # | Việc | Lợi ích thật | Rủi ro | Ghi chú |
|---|---|---|---|---|
| 1 | Build jar với `-Dsource.version=8 -Dtarget.version=8`, chỉ target `jar-libretro` | Tránh tụt về class 49; **không nhanh hơn đo được** (49 vs 52 bằng nhau) | Thấp | Xem mục 3 |
| 2 | `make -j$(nproc)` | Chỉ giảm thời gian CI | Không | Không ảnh hưởng binary |
| 3 | `strip --strip-unneeded` file `.so` | Nhỏ hơn trên thẻ SD | Mất symbol debug | Không tăng FPS |
| 4 | Đặt JVM flag qua `_JAVA_OPTIONS` (CDS, `-Xverify:none`, headless) | Nhanh lúc khởi động | Cần đo trên máy | Xem mục 5 |
| 5 | Hạ `freej2me_logginglevel`, bật speedhack/M3G option | **Cải thiện FPS rõ nhất** | Tuỳ game | Là option runtime, không phải build |

## 3. Java class target 8: nên giữ, nhưng không phải tăng tốc

### Chuyện gì đang xảy ra

`build.xml` của upstream đặt:

```xml
<property name="source.version" value="1.5"/>
<property name="target.version" value="1.5"/>
```

(`build.xml:3-4` @4666e8b)

Với `target=1.5`, javac sinh class **major 49**. Class dưới 50 không có
`StackMapTable`, nên JVM phải dùng bộ kiểm tra bytecode kiểu cũ (suy luận
kiểu), chậm hơn bộ kiểm tra dựa trên stack map của class 50+.

Điểm rối: bản jar **đang phát trên Nursery** lại là class **50**, vì nó được
build ngày 12/09, trước khi upstream hiện đại hoá `build.xml` (commit
`cc4a09c4`, 20/09, đổi 1.6 → 1.5). Còn bản build ngày 29/11 bằng recipe hiện
tại là class **49** — đã kiểm tra trực tiếp:

| Gói | Jar | Byte 7:8 | Class |
|---|---|---|---|
| Nursery (`FreeJ2ME.7z`, core 12/09) | 1.268.370 B | `00 32` | 50 |
| `beta-main` build 29/11 | 1.268.720 B | `00 31` | 49 |
| Sau khi sửa target 8 | — | `00 34` | 52 |

Vì vậy đổi sang target 8 **đảo ngược một bước lùi** so với bản đang chạy.
Nhưng đo thực tế trên Brick cho thấy nó **không nhanh hơn đo được**: cùng core
4666e8b, jar class 49 boot 8,44 s còn jar class 52 boot 8,43 s; chỉ đo riêng
đoạn tới `+READY` thì class 50 là 1,33 s, class 52 là 1,35 s. Giữ target 8 để
class file không cũ đi, không phải vì tốc độ.

Kiểm tra nhanh bất kỳ jar nào:

```bash
unzip -p freej2me_plus-lr.jar org/recompile/mobile/Mobile.class | xxd -l 8
# 00 31 = 49, 00 32 = 50, 00 34 = 52
```

### Vì sao an toàn

- Code đã được upstream build bằng JDK 8 từ lâu; CI hiện tại cũng build jar
  runtime với đúng cặp property này: `.github/workflows/libretro.yml:88`.
- `build.xml` compile với `bootclasspath=${compile.jdk.home}/lib/rt.jar`, tức
  là luôn biên dịch dựa trên API của JDK 8 đang chạy CI.

### Lệnh thay thế

```bash
# Thay cho "ant" trơn: chỉ build jar libretro, target class 8
ant -Dsource.version=8 -Dtarget.version=8 jar-libretro
```

`ant` trơn build cả jar standalone (không dùng đến) rồi mới tới jar libretro:
`build.xml:101`.

## 4. Những nút build khác (và có nên dùng không)

| Nút | Ở đâu | Kết luận |
|---|---|---|
| `-O3` | `Makefile:114-115` | Đang dùng; giữ nguyên. `-O2` gần như không khác vì chỉ đụng vòng pixel |
| `DEBUG=1` | `Makefile:110-112` | Đổi thành `-O0 -g`; chỉ dùng khi debug, không ship |
| `platform=linux-portable` | `Makefile:62-66` | Thêm `-nostdlib`, thiếu `-lm` → không link được; đừng dùng |
| `CC`/`CXX` | `Makefile:131` | Truyền **gcc** cho cả hai. Nếu truyền g++ thì `.so` kéo theo `libstdc++` không cần thiết. Bản hiện tại chỉ cần `libm`, `libc` |
| `-static-libgcc` | `LDFLAGS` | Không cần: binary hiện tại đã không phụ thuộc `libgcc_s` |
| `-j$(nproc)` | workflow | Nên thêm, chỉ nhanh CI |
| `javac debug="false"` | `build.xml` | Không đặt thì Ant mặc định bật debug info; tắt chỉ giảm size jar |
| `<jar compress="false">` | `build.xml:73,88` | Chưa đặt = nén. Bỏ nén giúp nạp class nhanh hơn một chút nhưng jar to gấp đôi; cần A/B |
| ProGuard/obfuscation/gradle | — | Dự án không có; đừng thêm |

## 5. JVM flag: cờ runtime, không phải cờ build

Core không truyền flag heap/GC nào và không đọc env. Có đúng hai đường can thiệp:

1. Đặt biến môi trường `_JAVA_OPTIONS` (hoặc `JAVA_TOOL_OPTIONS`) trong launch
   script của J2ME. Cả hai `libjvm.so` đang ship đều nhận biến này (đã kiểm tra
   bằng `strings`).
2. Sửa `freej2me_libretro.c:881-886` để thêm tham số — phải carry patch, chỉ
   nên làm nếu upstream nhận.

| Flag | Tác dụng | An toàn? | Đáng thử? |
|---|---|---|---|
| `-Xshare:dump` + ship `classes.jsa` | Class Data Sharing, giảm thời gian nạp class | Có, nhưng archive gắn với JRE version + kiến trúc + đường dẫn tuyệt đối; lệch thì fallback nếu để `-Xshare:auto` | Đo trên Brick: `-version` 0,22 s → 0,145 s, nhưng archive **20 MB**. Không đáng ship mặc định — xem mục 11 |
| `-Xverify:none` | Tắt kiểm tra bytecode của midlet | Chấp nhận được với máy chơi game (không phải sandbox bảo mật) | Thử, nhưng phải đo |
| `-Djava.awt.headless=true` | Không dò X11/GTK | Có; chế độ libretro không mở cửa sổ | Tuỳ chọn |
| `-XX:-UsePerfData` | Không ghi `/tmp/hsperfdata_*` | Có (mất `jstat`) | Tuỳ chọn |
| `-XX:+UseSerialGC` | Ép Serial GC | Có | Vô dụng: Brick 4 nhân/1 GB vẫn mặc định Serial (GC log in `DefNew`) |
| `-Xmx...` | Đổi heap | Max mặc định = 1/4 RAM (**32 MB trên máy 128 MB**), nhưng đây là **trần**, không phải cấp phát trước; initial = 1/64 RAM (**2 MB** trên 128 MB) | Chỉ đụng khi thấy OOM thật; tăng bừa dễ bị OOM killer, giảm bừa thì GC nhiều hơn |
| `-XX:MaxMetaspaceSize`, `-Xss` | Giới hạn metadata/stack | Rủi ro OOM/stack overflow | **Không** |
| `-server` | Chọn VM server | JRE armhf **không có** server VM | Không |
| `-XX:TieredStopAtLevel=1` | Bỏ C2 | aarch64 đang dùng server VM có C2 | Không |

Lưu ý về CDS: Adoptium không ship sẵn `classes.jsa`; phải tạo `-Xshare:dump`
**trên máy đích** tại đúng đường dẫn cuối (`/mnt/SDCARD/Emu/J2ME/jre...`), sau
khi đã trim JRE. Để `-Xshare:auto` để nếu archive không khớp thì JVM vẫn chạy
bình thường.

## 6. Cờ KHÔNG nên dùng, giải thích đơn giản

| Cờ | Vì sao không |
|---|---|
| `-march=native` | Build chạy trên runner x86-64/arm64 của GitHub, không phải máy đích. Vô nghĩa hoặc sai hẳn |
| `-mcpu=cortex-a7/a35/a53`, `-mtune=...`, `-mfpu=neon-vfpv4` | Một binary armhf phục vụ nhiều máy; cờ tối ưu cho một SoC có thể sinh lệnh máy khác không có. Fleet hiện tại toàn A7/A53/A55 nên rủi ro thấp, nhưng lợi ích cũng gần như bằng 0 |
| `-ffast-math`, `-Ofast` | Core gần như không có phép tính float (chỉ `aspect_ratio`, `freej2me_libretro.c:1296`). Upstream còn đang chuyển float sang fixed-point |
| `-flto` | Không có hook trong Makefile; toolchain buildroot cũ + version script + `--no-undefined` dễ vỡ; chỉ có 5 file C nên lợi ích không đáng |
| `-nostdlib`, `-static` | Core phải là `.so` nạp vào RetroArch; `-nostdlib` không link nổi |
| `-mfloat-abi=softfp` | JRE và RetroArch đều hard-float; trộn ABI là không nạp được |
| `-O0`/`DEBUG=1` khi ship | Chậm hơn, không có ích gì |
| `-XX:+AggressiveOpts` | Đã deprecated ở JDK 8, bật một mớ flag thử nghiệm không đoán được |

## 7. Chuyện VFPv4 của binary armhf: đã kiểm tra, không phải rủi ro hiện tại

Kiểm tra `.so` armhf đang phát trên Nursery:

```text
Tag_CPU_name: "7VE"
Tag_FP_arch: VFPv4-D16
Tag_ABI_VFP_args: VFP registers
Tag_CPU_unaligned_access: v6
```

Toolchain A30 biên dịch với giả định VFPv4. Câu hỏi đặt ra là có máy nào trong
fleet không có VFPv4 hay không. Đối chiếu danh sách thiết bị:

| Nhóm máy | Nhân | VFPv4? | Dùng bản armhf? |
|---|---|---|---|
| Miyoo Mini / Mini Plus / Mini V4 / A30 | Cortex-A7 (SoC Allwinner đời S3/A33) | Có | Có |
| Anbernic RG XX (`ANBERNIC_RGXX`), GKD Pixel 2 | Cortex-A53 (Allwinner H700, ARMv8-A 64-bit) | Có, kể cả khi chạy AArch32 | Không, chạy bản aarch64 |
| TrimUI Brick / Smart Pro | Cortex-A53 (Allwinner A133/A133P) | Có | Không |
| Miyoo Flip | Cortex-A53/A55 (aarch64) | Có | Không |
| RGB30 | Cortex-A55 (RK3566) | Có | Không |

Nguồn: datasheet Allwinner H700 (4× Cortex-A53, 64-bit ARMv8-A,
<https://www.allwinnertech.com/uploads/pdf/2021070513595227.pdf>), datasheet
Allwinner A133 (4× Cortex-A53, 64-bit ARMv8-A,
<https://www.allwinnertech.com/uploads/pdf/20210803142431e6.pdf>), và comment
trong spruceOS: `App/BootLogo/install_logo.sh:301` gọi RG XX là "Anbernic H700
(the RG XX line)". **Brick không phải H700**: device-tree của máy đọc
`compatible = allwinner,a133`, `arm,sun50iw10p1`; `CPU part 0xd03` = Cortex-A53.
Cả hai SoC đều dùng nhân A53 nhưng là hai chip khác nhau.

Kết luận: **fleet hiện tại không có Cortex-A9/A5**, nên binary armhf khai báo
VFPv4 không phải lỗi tiềm ẩn. Chỉ cần để ý nếu sau này thêm máy armhf đời cũ.
Guard dưới đây là tuỳ chọn, thêm vào workflow để chặn build sai ABI:

```bash
readelf -A "$out" | grep -q 'Tag_ABI_VFP_args: VFP registers' || {
  echo "::error::$out is not hard-float"; exit 1; }
```

## 8. Đóng gói: vài điều dễ làm sai

- **Tên jar là hợp đồng ngầm.** `.so` tìm đúng tên `freej2me_plus-lr.jar`
  (`freej2me_libretro.c:41-45`) và `build.xml:88`. Đổi tên không lỗi lúc build,
  chỉ lỗi lúc chạy với thông báo chung "không thấy jar trong system dir".
- **Bundled JRE không phải cách tăng tốc.** Đó là mô hình đóng gói khác: core
  tìm `system/freej2me_plus_runtime_<platform>.tar.gz`, giải nén bằng `tar` của
  máy, rồi đòi jar nằm cạnh `bin/` của runtime chứ không phải trong `BIOS/`
  (`bundled_jre.c:216-229`). Upstream chỉ build runtime cho linux-x64,
  linux-arm64, windows, macOS — **không có 32-bit ARM**, nên armhf vẫn phải
  dùng JRE của mình.
- **JRE armhf báo `OS_ARCH="aarch32"`** trong file `release`; mọi logic đường
  dẫn phải dùng `lib/aarch32`, không phải `lib/arm`.
- **Jar và `.so` phải cùng một build.** Giao thức core↔jar đổi giữa các bản
  (header phình từ 15 lên 16 byte, `freej2me_libretro.h` đổi rất nhiều trong
  189 commit từ 12/09 đến 04/12). Ghép jar mới với core cũ: app dừng ngay sau
  dòng `Loading MIDlet`, log chỉ 66 byte, không báo lỗi rõ. Khi cập nhật gói,
  thay **đồng thời** `cores64/`, `cores/`, `BIOS/*.jar` và `.info` từ cùng
  artifact.
- `.so` hiện đang ship **chưa strip**; strip chỉ giảm dung lượng thẻ.

## 9. Thay đổi cụ thể cho workflow

File `.github/workflows/build-freej2me_plus.yml`:

```diff
       - name: Build jar
         run: |
           sudo apt-get update
           sudo apt-get install -y ant fonts-dejavu-core
           cd freej2me
-          ant
+          # Class major 52 (có StackMapTable) thay vì 49; đúng cặp property
+          # upstream dùng cho jar runtime.
+          ant -Dsource.version=8 -Dtarget.version=8 jar-libretro
           ls -l build/
```

```diff
             docker run --rm -v ${{ github.workspace }}:/work \
               -w /work/freej2me/src/libretro "$image" \
-              sh -c "make clean >/dev/null 2>&1; make platform=unix CC=$cc CXX=$cc"
+              sh -c "make clean >/dev/null 2>&1; make -j\$(nproc) platform=unix CC=$cc CXX=$cc"
```

Nếu muốn thử `-O2` (không khuyến nghị merge khi chưa đo):

```bash
# Lưu ý: Makefile nối thêm cờ bằng "+=", nên khi override CFLAGS trên dòng lệnh
# phải tự thêm lại include path và -D__LIBRETRO__.
make platform=unix CC=$cc CXX=$cc \
  CFLAGS="-O2 -Wall -Wno-unused-result -D__LIBRETRO__ -Ideps/libretro-common/include"
```

## 10. Cách đo trên máy (A/B)

Mỗi lần chỉ đổi một thứ; cùng midlet, cùng core option, cùng thẻ, cắm sạc;
chạy 3 lần theo kiểu A/B/B/A rồi lấy trung vị.

| Bài đo | Cách làm |
|---|---|
| JVM khởi động | 10 lần `time $JRE/bin/java -version`; sau đó 5 lần chạy jar tới dòng `+READY` |
| Class 49/50/52 | Lặp bài trên với jar đổi target; xác nhận bằng `xxd` |
| Jar nén/không nén | Lặp bài trên + so dung lượng zip |
| Boot game | Đo mốc log `System Path:` → `All preparations done and java app is ready.` (`freej2me_libretro.c:888,913`) |
| FPS ổn định | Bật ShowFPS, đứng yên một cảnh 60 giây, lấy min/trung vị; kèm `top` xem CPU% của tiến trình `java` |
| Bộ nhớ | Sau 5 phút: `grep VmHWM /proc/$(pidof java)/status` |
| Log I/O | So kích thước `FreeJ2ME.log` sau 60 giây ở mức Info và Warning |

Chỉ chấp nhận thay đổi nếu trung vị dịch nhiều hơn độ tản mát giữa các lần chạy.
Ghi lại độ tản mát đó khi báo cáo.

## 11. Đo thực tế trên TrimUI Brick (2026-12-05)

Máy đo: TrimUI Brick, **Allwinner A133P** (Cortex-A53), aarch64, 4 nhân, RAM
997.888 KB (~974 MB), spruceOS, gói J2ME Nursery (JRE Temurin 1.8.0_504),
game Bomber 2. Brick dùng A133P, **không phải H700** (H700 là SoC của dòng
Anbernic RG XX); cả hai chỉ giống nhau ở nhân Cortex-A53. Xác nhận trên máy:
`/proc/device-tree/compatible` = `allwinner,a133`, `arm,sun50iw10p1`;
`CPU part 0xd03`. Đo qua SSH; jar/core mới chỉ thay tạm để đo rồi đã hoàn
nguyên bản cũ, file test đã xoá.

| Hạng mục | Kết quả |
|---|---|
| Heap mặc định | Initial 16.777.216 B (~16 MB), Max 255.852.544 B (~244 MB) |
| GC mặc định | Serial; GC log in `DefNew`, không cần đặt `-XX:+UseSerialGC` |
| CDS dump | chạy 2,6 s, tạo `classes.jsa` **20.279.296 B**; `-Xshare:on -version` in `sharing` |
| Boot `java -version` (5 lần) | không CDS: 0,22 / 0,22 / 0,22 / 0,22 / 0,26 s; có CDS: 0,14–0,15 s |
| Bomber 2 | heap sống sau GC ~20,5 MB; heap committed 37.164 KB; 24 GC trong ~17 s |
| Bộ nhớ tiến trình | `java.real` RSS 131.072 KB, HWM 131.104 KB; RetroArch RSS 52.304 KB |
| `_JAVA_OPTIONS` | Có tác dụng: `-Xloggc:/tmp/gc.log` sinh file, GC log ghi đúng |

Cách đọc các con số này:

- **Heap max không phải chiếm trước.** Trên Brick, trần 244 MB nhưng JVM khởi
  đầu chỉ 16 MB và lớn dần. Trên máy 128 MB, trần là 32 MB nhưng khởi đầu chỉ
  2 MB (1/64 RAM); phần chưa dùng không chiếm RAM.
- **Game nhẹ đã dùng ~20,5 MB heap sống.** Với trần 32 MB trên Miyoo Mini, dư
  khoảng 11 MB. Game nặng hơn có thể chạm trần → GC nhiều hơn hoặc OOM. Vì vậy
  **không nên hạ trần**; chỉ nâng khi có bằng chứng OOM.
- **GC khá thường xuyên:** 24 lần trong 17 s, mỗi lần 16–28 ms, tức khoảng 3%
  thời gian CPU trên Brick. Trên armhf C1 (chậm hơn) tỷ lệ này sẽ cao hơn; đây
  là lý do option half-res/M3G có tác dụng rõ.
- **RSS không cộng dồn để so với RAM.** RSS 131 MB của Java gồm cả trang chia
  sẻ (JRE, CDS); trên máy 32-bit con số này nhỏ hơn nhiều.
- **CDS chỉ đáng nếu boot là vấn đề:** tiết kiệm 75 ms cho `-version`, nhưng
  archive 20 MB nằm trong zip và trên thẻ. Không nên ship mặc định.

### A/B target 8 và gói mới (cùng Brick, game Bomber 2)

Boot đủ = từ lúc chạy script launch tới khi `FreeJ2ME.log` ngừng tăng (game đã
nạp xong class). Ba lần mỗi cấu hình, cùng máy, cùng thẻ.

| Cấu hình | Ba lần đo | Trung vị |
|---|---|---|
| Gói cũ: jar class 50 + core 12/09 | 9,92 / 10,06 / 10,08 | **10,06 s** |
| Gói mới: jar class 52 + core 4666e8b | 8,43 / 8,43 / 8,43 | **8,43 s** |
| Đối chứng: jar class 49 + core 4666e8b | 8,76 / 8,44 / 8,17 | **8,44 s** |
| Riêng tới `+READY`: class 50 vs 52 (7 lần) | 1,33 vs 1,35 | **không khác** |

Kết luận:

- Gói mới nhanh hơn gói cũ ~1,6 s, nhưng **không phải nhờ target 8**: ghép
  cùng core 4666e8b thì jar 49 và 52 boot bằng nhau (8,44 vs 8,43 s). Phần nhanh
  hơn đến từ 189 commit upstream (core, protocol, frame rendering).
- Vì vậy giữ target 8 như biện pháp vệ sinh class file, **không quảng cáo là
  tăng tốc**.
- Ghép jar mới với core cũ hỏng ngay: app dừng sau `Loading MIDlet`, log 66
  byte. Luôn thay jar + core cùng một artifact.

## 12. Các câu hỏi mở: cái nào đã trả lời

1. **Đo trên A7 và A53?** Đo được A53 (Brick A133P). A7 (Miyoo Mini)
   **chưa đo** vì không có máy; mọi suy luận cho A7 trong tài liệu này là lý
   thuyết. Số đo trên Brick không đại diện cho H700 (RG XX) dù cùng nhân A53.
2. **CDS hoạt động thế nào?** Xem giải thích dưới đây. Kỹ thuật đã chạy sạch
   trên Brick, nhưng chi phí 20 MB lớn hơn lợi ích 75 ms, nên không ship.
3. **VFPv4?** Đã trả lời ở mục 7: fleet hiện tại toàn A7/A53/A55, không có
   Cortex-A9/A5, nên an toàn.
4. **32 MB heap có nhiều không?** Đó là **trần**, không phải cấp phát trước;
   khởi đầu chỉ 2 MB trên máy 128 MB. Đo thực tế: game nhẹ dùng ~20,5 MB heap
   sống. Không cần chỉnh trừ khi gặp OOM; nếu chỉnh thì nên đo `VmHWM` trước.
5. **Phải chăng phần lớn cải thiện đến từ option?** Đúng. Trên armhf, JVM chỉ
   có Client VM (C1), không có cờ nào bật C2. Thứ tự ưu tiên thực tế:
   speedhack/half-res/M3G option → hạ log level → CDS (nếu thật sự cần boot
   nhanh). Target 8 chỉ là vệ sinh class file, đo được là **không nhanh hơn**;
   cờ compiler cũng gần như không đóng góp.
6. **`_JAVA_OPTIONS` có sống qua launch script?** Có, đã xác nhận trên Brick:
   biến được export trong lệnh stage và JVM con nhận đúng. Chưa xác nhận trên
   armhf (không có máy), nhưng cơ chế là kế thừa môi trường của tiến trình cha,
   không phụ thuộc kiến trúc.

### CDS giải thích ngắn gọn

CDS (Class Data Sharing) = JVM chuẩn bị sẵn một file chứa các class nền của
JDK đã được parse. Lúc chạy, JVM mmap file đó thay vì mở `rt.jar` và parse lại
từng class. Ví dụ đời thường: thay vì mỗi sáng nấu lại nồi cơm, hâm lại phần
đã nấu sẵn.

Ba ràng buộc khiến nó dễ hỏng:

- **Đúng bản JRE:** archive tạo bằng 1.8.0_504 không dùng được cho 1.8.0_514.
- **Đúng kiến trúc:** aarch64 và armhf có archive riêng.
- **Đúng đường dẫn tuyệt đối:** JDK 8 ghi đường dẫn boot classpath vào archive.
  Đổi chỗ JRE (kể cả đổi mount) là archive không khớp.

Vì vậy phải dump **trên máy đích, sau khi đã trim JRE, tại đúng đường dẫn
cuối**. Cách làm và kiểm tra:

```bash
JRE=/mnt/SDCARD/Emu/J2ME/jre
$JRE/bin/java -Xshare:dump
# Phải in "sharing" và không có "shared class paths mismatch"
$JRE/bin/java -Xshare:on -version
```

Nếu để `-Xshare:auto` (mặc định), archive không khớp sẽ bị bỏ qua và JVM vẫn
chạy; nếu để `-Xshare:on`, JVM báo lỗi rõ ràng. Chỉ nên ship `classes.jsa` sau
khi `-Xshare:on` chạy sạch trên máy thật.

Vị trí file sau khi dump: `jre/lib/aarch64/server/classes.jsa` (bản aarch64) và
`jre32/lib/aarch32/client/classes.jsa` (bản armhf, Client VM).
