##การขึ้นทะเบียนแอพพลิเคชัน
ก่อนที่ระบบปฏิบัติการจะสร้างหน้าต่างให้กับแอพพลิเคชันของเรานั้น มันจะต้องรู้ว่าเราต้องการให้หน้าต่างของเรามีรูปร่างหน้าตาเป็นอย่างไร ดังนั้นเราจะต้องทำการขึ้นทะเบียนแอพพลิเคชั่นกับระบบปฏิบัติการก่อน เพื่อที่จะให้ระบบปฏิบัติการสามารถสร้างหน้าต่างให้เราได้อย่างถูกต้อง เราสามารถกำหนดได้เองทั้งหมด ไม่ว่าจะเป็นตำแหน่งขนาดลักษณะ cursor ลักษณะ icon ฯลฯ

ในการขึ้นทะเบียนแอพพลิเคชันนั้น เราต้องระบุลักษณะที่ต้องการเข้าไปในพารามิเตอร์ต่างๆ ของ struct ที่ชื่อว่า WNDCLASS จากนั้นจึงส่งค่าที่อยู่ใน  struct นี้ไปขึ้นทะเบียนกับระบบปฏิบัติการโดยใช้ฟังก์ชัน RegisterClass()

```C
5 int   WINAPI WinMain (HINSTANCE hInstance, HINSTANCE hPrevInstance,
6       LPSTR lpszCmdLine, int nCmdShow)
7 {
8   WNDCLASS wc;
9   HWND hwnd;
10  MSG msg;
11  /***************** 1. Define Windows class ****************************/
12  wc.style = 0; // Class style
13  wc.lpfnWndProc = (WNDPROC) WndProc; // Window procedure address
14  wc.cbClsExtra = 0; // Class extra bytes
15  wc.cbWndExtra = 0; // Window extra bytes
16  wc.hInstance = hInstance; // Instance handle
17  wc.hIcon = LoadIcon (NULL, IDI_WINLOGO); // Icon handle
18  wc.hCursor = LoadCursor (NULL, IDC_ARROW); // Cursor handle
19  wc.hbrBackground = (HBRUSH) (COLOR_WINDOW + 1); // Background color
20  wc.lpszMenuName = NULL; // Menu name
21  wc.lpszClassName = "MyWndClass"; // WNDCLASS name
22
23  /***************** 2. Register the Windows class **********************/
24
25  RegisterClass (&wc);
26
```
##อธิบายโปรแกรม
 ในโปรแกรมบรรทัดที่ 8  เราจะสร้างตัวแปร ```wc``` จาก struct ที่ชื่อ WNDCLASS ซึ่งมีรายละเอียดดังต่อไปนี้ 
```c
typedef struct tagWNDCLASS {
  UINT      style;
  WNDPROC   lpfnWndProc;
  int       cbClsExtra;
  int       cbWndExtra;
  HINSTANCE hInstance;
  HICON     hIcon;
  HCURSOR   hCursor;
  HBRUSH    hbrBackground;
  LPCTSTR   lpszMenuName;
  LPCTSTR   lpszClassName;
} WNDCLASS, *PWNDCLASS;
```

ดูรายละเอียดเพิ่มเติมได้จาก [WNDCLASS structure](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633576(v=vs.85).aspx)
 

