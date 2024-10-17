1.你好，请问一下，像这种函数如何mock不同的值啊，结果以指针参数的方式获取
![image](https://github.com/user-attachments/assets/8b78060e-2b87-4ad0-a9de-6d789ab411c0)
A: 可以通过 Apply方法，在里面断言参数的类型，然后再给其赋值，参考：
![image](https://github.com/user-attachments/assets/3858bd8e-e1e4-4819-8241-46df13d3c41d)
