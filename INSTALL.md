# Cách cài đặt đúng

Repository profile phải có cấu trúc:

```text
ladailoc/
├── README.md
└── assets/
    ├── mission-header.svg
    ├── orbit-divider.svg
    ├── tech-orbit.svg
    ├── project-nihongo.svg
    ├── project-library.svg
    ├── project-calendar.svg
    ├── project-spotify.svg
    └── mission-footer.svg
```

Không sao chép phần chữ đã được render trong ChatGPT/GitHub Preview.
Hãy dùng trực tiếp file README.md trong gói này.

Sau đó:

```bash
git add README.md assets
git commit -m "fix: upload profile assets and restore markdown"
git push origin main
```
