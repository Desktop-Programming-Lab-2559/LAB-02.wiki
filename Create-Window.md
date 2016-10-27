#การสร้าง windows
 เมื่อมีการขึ้นทะเบียนแอพพลิเคชั่นกับระบบปฏิบัติการเรียบร้อยแล้ว เราก็สามารถสร้างหน้าต่างโปรแกรม โดยการใช้รายละเอียดตาม class ที่ขึ้นทะเบียนไว้ได้ทันที โดยใช้ฟังก์ชัน CreateWindows() โดยมีรายละเอียดการเรียกใช้ดังนี้
```c
27  /***************** 3. Create window **********************/
28  hwnd = CreateWindow (
29      "MyWndClass", // WNDCLASS name
30      "SDK Application", // Window title
31      WS_OVERLAPPEDWINDOW, // Window style
32      CW_USEDEFAULT, // Horizontal position
33      CW_USEDEFAULT, // Vertical position
34      CW_USEDEFAULT, // Initial width
35      CW_USEDEFAULT, // Initial height
36      HWND_DESKTOP, // Handle of parent window
37      NULL, // Menu handle
38      hInstance, // Application's instance handle
39      NULL // Window-creation data
40  );
41
42  /***************** 4. Display the window **********************/
43  ShowWindow (hwnd, nCmdShow);
44  UpdateWindow (hwnd);
```


