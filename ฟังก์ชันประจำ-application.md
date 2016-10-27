#ฟังก์ชันประจำ application
เมื่อเราสร้างหน้าต่าง และ message loop แล้ว แอพพลิเคชันของเราสามารถตอบสนองต่อการใช้งานของผู้ใช้ เมื่อผู้ใช้ทำงานกับชิ้นส่วนต่างๆ ชิ้นส่วนเหล่านั้นจะส่งข่าวสารไปยังคิวข่าวสารของระบบปฏิบัติการ จากนั้นระบบปฏิบัติจะสื่อสารกับแอพพลิเคชันของเราผ่าน callback function ซึ่งเราไปขึ้นทะเบียนไว้ 

ภายใน callback function เราจะต้องทำการเลือกฟังก์ชั่นที่เหมาะสมมารองรับข่าวสารที่ระบบปฏิบัติการส่งมาให้ ถ้าข่าวสารนั้น ไม่ตรงกับที่เราต้องการ ก็หมายความว่าอาจจะเป็นข่าวสารสำหรับแอพพลิเคชั่นตัวอื่น เราก็จะต้องส่งข่าวสารนั้นกลับคืนไปให้ระบบปฏิบัติการ 
```C
54 LRESULT CALLBACK WndProc (HWND hwnd, UINT message, WPARAM wParam,
55  LPARAM lParam)
56 {
57  PAINTSTRUCT ps;
58  HDC hdc;
59
60  switch (message) {
61
62  case WM_PAINT:
63      hdc = BeginPaint (hwnd, &ps);
64      Ellipse (hdc, 10, 10, 200, 100);
65      EndPaint (hwnd, &ps);
66      return 0;
67
68  case WM_DESTROY:
69      PostQuitMessage (0);
70      return 0;
71  }
72  return DefWindowProc (hwnd, message, wParam, lParam);
73 }
```