# flask-news

เว็บข่าวจำลองด้วย Flask (วิชา 01204223)

## วิธีรันในเครื่อง (Windows cmd)

```bat
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
set FLASK_APP=main.py
flask run --debug
```

เปิดดูที่ `http://localhost:5000`

## ฟีเจอร์ที่ทำไว้
- หน้าแรกแสดงรายการข่าว + เวลาปัจจุบัน
- กดดูรายละเอียดข่าวแต่ละอัน (`/news/<id>/`)
- ฟอร์มเพิ่มข่าวใหม่ (`POST /news/create/` แล้ว redirect กลับหน้าแรก)
- แต่งหน้าเว็บด้วย `static/css/style.css`
