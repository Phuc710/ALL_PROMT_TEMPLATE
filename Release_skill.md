Hãy đóng vai Senior DevOps & Release Engineer, thực hiện chuẩn hóa toàn diện hệ thống Build, Release, Git Isolation, CI/CD Local và Auto-Onboarding cho project hiện tại theo đúng kiến trúc chuẩn bên dưới.

Thông tin cấu hình (nếu bỏ trống, hãy tự đọc từ .env, .env.example, git remote -v, hoặc config hiện có của repo — TUYỆT ĐỐI KHÔNG hardcode secret hoặc bịa thông số):

Project Name / Slug: <AUTO_DETECT_FROM_REPO>
GitHub DEV Repo: <AUTO_DETECT_OR_ASK>
Deploy Branch: <AUTO_DETECT_OR_MAIN>
SSH Host / Port / User: <AUTO_DETECT_FROM_ENV_OR_ASK>
Remote App Dir / Remote Bare Repo: <AUTO_DETECT_FROM_ENV_OR_ASK>
GIAI ĐOẠN 1: KHẢO SÁT & DỌN DẸP (INSPECT & CLEAN)
Quét toàn bộ cấu trúc repo hiện tại để nhận diện stack (PHP / Go / Node / Python), thư mục build output (dist/, bin/, vendor/, node_modules/), các file script cũ ở root (push.bat, pull.bat, start.bat, *.ps1, *.sh), .gitignore, và git status / git ls-files.
Lập Plan ngắn gọn liệt kê:
Những file/thư mục rác hoặc script thừa/trùng lặp cần xóa hoặc gộp vào scripts/.
Những thư mục build output đang bị Git tracking nhầm (ví dụ public/assets/dist/, connectors/go/bin/, assets/dist/, build/).
Thực hiện Generated Artifact Isolation:
Cập nhật .gitignore chuẩn (tách riêng Build artifacts, Dependencies, Runtime logs/cache/tmp, .env & .env.* trừ .env.example, Source maps *.map/*.prof, IDE, và các file nhạy cảm/key local).
Kiểm tra các thư mục generated output đang bị Git track và chạy git rm -r --cached --ignore-unmatch <path> (CHỈ gỡ khỏi Git index, KHÔNG xóa file local).
GIAI ĐOẠN 2: PHÂN TÁCH NGHIÊM NGẶT DEV VS PRODUCTION ARTIFACT

Áp dụng đúng ma trận phân loại:

Git DEV (Private Repo): PHP/Go/JS/CSS source gốc, Unit tests, Documentation DEV, Hướng dẫn cài đặt, Database migrations, Build scripts (scripts/), .env.example. Cấm đưa lên Git DEV: PHP đã encode, Go binary (.exe/Linux), JS obfuscated, CSS minified, asset manifest, node_modules, vendor, .env thật, DB chứa dữ liệu thật, logs/cache/tmp, *.map, private SSH keys.
Production Artifact (Hosting / Khách hàng — Runtime Only): Protected/Encoded PHP (nếu project dùng encoder), Compiled Go Linux binary (hoặc .exe nếu bản Windows), Bundled/Obfuscated JS, Minified CSS, Asset manifest, Runtime dependencies (vendor prod), Hướng dẫn cài đặt, Database migrations cần thiết, License runtime, cùng 4 file metadata ở root bản đóng gói: LICENSE, VERSION, release.json, checksums.sha256. Cấm tuyệt đối trên Hosting: source .go, source JS/CSS gốc, unit tests, docs DEV, build scripts, node_modules, .env mẫu/secret lộ, *.map.
GIAI ĐOẠN 3: MODULE HÓA THƯ MỤC scripts/

Không nhồi toàn bộ logic vào một file PowerShell hay .bat. Chia thành các module độc lập trong scripts/ (chỉ tạo các module phù hợp với stack thực tế của project):

text
scripts/
├── pipeline.ps1            # Điều phối 15 bước chuẩn
├── validate.ps1            # Preflight & kiểm tra secret / conflict
├── test.ps1                # Quality Gate (PHP lint, Go test, Frontend test...)
├── build-go.ps1            # Compile Go đúng OS/Arch (nếu có Go)
├── build-assets.mjs        # Bundle, minify, obfuscate, generate manifest (nếu có Frontend)
├── encode-php.ps1          # Bảo vệ mã nguồn PHP thương mại (nếu có PHP encoder)
├── package-release.ps1     # Chỉ copy runtime files theo allowlist + sinh VERSION/release.json/LICENSE
├── verify-release.ps1      # Kiểm tra checksums.sha256, file cấm, runtime dependencies
├── deploy-ssh.ps1          # Đẩy production artifact lên hosting qua SSH
├── rollback.ps1            # Khôi phục release trước
├── production-commit.mjs   # Chuẩn hóa commit & release metadata
└── config/
    └── production.json     # Allowlist, denylist, target OS/arch, paths (không chứa secret)
GIAI ĐOẠN 4: CHUẨN HÓA LUỒNG push.bat (15 BƯỚC) + pull.bat + deploy-setup.ps1
push.bat gọi scripts/pipeline.ps1 hỗ trợ đầy đủ các cờ chuẩn:
push.bat (Full build, test, Git push DEV, SSH deploy)
push.bat -Message "Update API" (Deploy kèm commit message)
push.bat -BuildOnly (Chỉ build production)
push.bat -SourceOnly (Chỉ đồng bộ Git DEV)
push.bat -ReleaseOnly (Đóng gói sản phẩm thương mại)
push.bat -DeployOnly (Deploy artifact đã xác minh)
push.bat -Clean (Dọn generated artifacts)
push.bat -Rollback (Khôi phục release trước)
push.bat -Fast (Build nhanh kiểm thử local — CẤM cho -Fast bỏ qua Quality Gate khi deploy production)
Đảm bảo đủ 15 bước: 1. Preflight → 2. Source Sync → 3. Source Snapshot (Git SHA) → 4. Clean Workspace (build từ commit) → 5. Dependencies (theo lockfile) → 6. Quality Gate → 7. Compile Go → 8. Build Assets → 9. Encode PHP → 10. Package (Allowlist) → 11. Verify (checksum + file cấm) → 12. Git Push (GitHub Private) → 13. SSH Deploy → 14. Health Check → 15. Finalize / Rollback.
pull.bat: Đồng bộ source từ GitHub DEV (pull --rebase --autostash), kiểm tra env/dependencies, hoặc kéo dữ liệu/log an toàn từ hosting theo cấu hình PULL_SSH_* trong .env.
deploy-setup.ps1 (Local CI/CD & Dev Onboarding trên Windows):
Tự kiểm tra & cài công cụ thiếu (git, ssh, php, node/npm, composer) qua winget nếu cần.
Tự tạo thư mục storage/* cần thiết và copy .env từ .env.example nếu chưa có.
Tự cài vendor/ (composer install) và node_modules/ (npm install) + build assets ban đầu nếu thiếu.
MỖI PROJECT 1 SSH KEY RIÊNG: Tạo hoặc xác định SSH key ed25519 riêng cho project tại ~/.ssh/<project_slug>_deploy (tuyệt đối KHÔNG dùng chung key với project khác, KHÔNG commit private key vào Git), khóa quyền NTFS qua icacls (chỉ current user đọc), ghi block cấu hình SSH riêng vào ~/.ssh/config bằng marker # >>> <PROJECT>_PROD_START >>> / # <<< <PROJECT>_PROD_END <<< với IdentitiesOnly yes.
Tự điền các biến PULL_SSH_HOST, PULL_SSH_PORT, PULL_SSH_USER, PULL_SSH_KEY, PULL_REMOTE_APP_DIR vào .env nếu đang trống.
Tách bạch hoàn toàn 2 remote Git: origin (GitHub Private DEV) và hosting (SSH bare repo qua alias), bật pull.rebase true, rebase.autoStash true, core.hooksPath .githooks.
Test kết nối git ls-remote tới hosting bare repo; nếu chưa authorize thì in ra Public Key để copy vào Hosting/OnePanel.
GIAI ĐOẠN 5: TỰ ĐỘNG SINH BỘ SKILL & RULE CHUẨN CHO PROJECT

Sau khi hoàn thành code & chuẩn hóa toàn bộ file trên, hãy tự động tạo bộ tài liệu chuẩn cho các phiên AI làm việc sau này trong project:

Skill: .agents/skills/<project_slug>-production-release/SKILL.md — ghi rõ kiến trúc 15 bước, danh sách script trong scripts/, cách chạy các flag của push.bat, quy tắc DEV vs Production, và quy trình rollback/verify.
Rule: .agents/rules/PRODUCTION_RELEASE_STANDARD.md (và cập nhật AGENTS.md nếu có) — khóa cứng các quy tắc:
Cấm commit generated artifacts, secret, hoặc private key vào Git.
Mọi thay đổi pipeline phải sửa vào module tương ứng trong scripts/, không nhồi logic vào .bat.
-Fast không bao giờ được bỏ qua Quality Gate khi deploy production.
Mỗi project dùng 1 SSH key riêng biệt.
GIAI ĐOẠN 6: KIỂM THỬ & BÁO CÁO
Chạy kiểm tra cú pháp toàn bộ script đã tạo (powershell syntax check, node --check, php -l nếu có) và chạy thử push.bat -Clean / dry-run hoặc validate.ps1 ở chế độ an toàn (không push/deploy thật khi chưa được lệnh).
Báo cáo rõ: (1) Các file rác/trùng đã dọn, (2) Các thư mục đã gỡ khỏi Git tracking, (3) Danh sách file scripts/, push.bat, pull.bat, deploy-setup.ps1, SKILL.md, RULE đã tạo, (4) Kết quả kiểm tra thực tế, và (5) Các thông số .env / SSH public key anh cần điền hoặc authorize nốt.
