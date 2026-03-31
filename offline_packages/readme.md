Cách cài đặt Offline:
Bạn chỉ cần mang thư mục offline_packages sang máy mới và chạy lệnh sau trong thư mục đó:

1 # Cài đặt package chính và chỉ định npm lấy các dependency từ các file .tgz có sẵn
2 npm install ./google-gemini-cli-0.35.3.tgz --offline --cache ./npm-cache

Hoặc nếu bạn muốn cài đặt tất cả các file trong đó:
1 npm install ./*.tgz --offline

Lưu ý: Vì npm vẫn có thể yêu cầu các sub-dependencies (dependency của dependency), cách tốt nhất là bạn nén thư mục
node_modules hiện tại sau khi đã chạy npm prune --production. Tuy nhiên, với các file .tgz tôi vừa tạo, bạn đã có một
bộ cài đặt rất gọn nhẹ và đúng tiêu chuẩn.
