## interface mock失败

Q:
![image](https://github.com/user-attachments/assets/30f2175c-95e1-418d-ac1f-ab740fcf2d04)
![image](https://github.com/user-attachments/assets/7cb637fe-c039-4b49-b3b5-dc67470175b7)
想问下，昨天参考了你的回答以及git上的范例，我理解正常用到接口mock的场景可能是这样的，但是我单测中好像mock没有生效。
![image](https://github.com/user-attachments/assets/ebb59b32-7cd5-4bcb-b27f-41c6c00a5164)

A:
interface变量是值传递的，mock其实最mockDemo生效了。需要再把mockDemo传递给到args.demo