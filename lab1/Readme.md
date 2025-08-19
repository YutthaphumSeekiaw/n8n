docker-compose up -d
docker-compose ps
http://localhost:5678
docker-compose down
docker-compose stop
docker-compose start

การอัปเดต n8n เป็นเวอร์ชันล่าสุด
หยุดและลบ containers ก่อน
docker-compose down
Download image ใหม่ที่จำเป็น
docker-compose pull
ติดตั้ง Container ที่จำเป็น
docker-compose up -d
การดูล็อก
docker-compose logs -f n8n


https://data-espresso.com/install-n8n-local-with-docker/