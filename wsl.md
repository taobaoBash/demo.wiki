### wsl右键打开当前目录
1. [win]+r,输入regedit运行打开注册表编辑器.
2. 找到注册表中这个文件夹计算机\HKEY_CLASSES_ROOT\Directory\Background\shell\,
3. 选中shell这个文件夹右键新建一个项,双击默认这个值,改为Bash here,好这就是我们右键后应该出现的名字了,桌面右键一下应该可以看到了
4. 在默认下面加一个字符串值,名称为Icon,双击将它的值改为你想要的图标的地址,可以是.ico和.exe文件.
5. 在Bash here下新建一个项,项名称为command,将这个项的默认的值改为Ubuntu的exe文件地址,我的是"C:\Windows\System32\bash.exe",注意两边要双引号.