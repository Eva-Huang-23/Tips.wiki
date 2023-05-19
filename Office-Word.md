# 字体
***

## 样式修改

创建不同字体样式，以便后续的格式统一，就无需手动一次次修改：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/96b658bd-7ebd-4c4b-b0bd-f455ce7f564c)

注意，“插入题注”可能会产生专有的题注样式，但是在书写中中英文题注的要求是不一样的，因此需要重新创建新的中英文样式：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/e425fb06-a0f4-4ba8-875d-63033575e7e6)

## 插入题注与交叉引用

在对图表公式进行编号之后，使用交叉引用进行标注在文中的显示:

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/0b9448be-65ef-4c2d-a528-8ba380ae7de1)

选择引用内容得到想要效果:

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/0eef6e25-db72-4d0a-aaf1-ca0168ef55e7)

## 链接代码格式

某些时候文档中链接内容会变化成超链接代码，而不是显示文字：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/43b6cc66-1dec-4714-b807-56df52c0dec6)

通过“winds”+“alt”+“F9”来切换代码格式：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/18317592-59d9-4df5-9412-8c545c4a8738)

## 延续上行格式但显示换行

一般在段前段后有操作的的文字，换行后格式就变化了：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/1400e9c1-a379-4be2-b9de-bec0c2318196)

但是有时想要延续同一段额格式不变，但内容实现换行，使用“shift+enter”之后使得延续了上一行，但是显示是换行了：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/a78c0d4b-7823-41d4-be5c-e811a6d8484b)

## 实际换行但显示延续上行格式不变

先enter，再在原位置处ctrl+alt+enter，就会出现换行符号，但是内容并没有换：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/f559455c-9c37-4631-8b99-108423cba2e2)

# 公式
***

## 长公式对齐

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/d8aa7901-c6f1-4d85-b8d4-30ec3b9e1940)

先在分节处软回车（Shift+Enter）：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/bff2e6d6-ca8f-47b1-b024-4116a617bad6)

再把光标放在符号前，右键选着“在此字符处对齐”即可：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/fcb22131-af40-4b80-bef5-93f80bceaf9d)

## 设置公式框与自动编号

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/171c660f-885a-40ea-854a-605d8f8affd6)

在表格最右侧的单元格设置编号：

1、选择“引用”，插入“题注”

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/73420f6f-7b9e-4237-a148-1e8ea572a521)

2、选择“公式”，然后勾选“从题注中排除标签”：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/e71c8bab-ffa4-4f9b-b9d2-11805201d8e5)

3、编号将会出现在表格的上方，剪切到表格右侧单元的括号里：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/33f4891a-05bb-4e29-be10-baf7ed859a75)

4、选择公式的表格保存到“插入”“文档部件”的“公式”库的word模板里:

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/d837fdf8-bf75-4512-ba12-22008a14d0de)

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/61570f33-af77-4c4e-bd4d-b9804c8f8976)

5、这样下次可以直接在“公式”里插入，且自动编号。

6、选中文档，按“F9”键实现全域的编号更新。

## 公式居中，但编号右端对齐，且交叉引用

创建新样式，并在样式里设置制表位（即tab键）。

第一处制表符的位置选择当前页面居中，第二处选择当前页面最右端（在“布局”中看当前页边距）：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/719ed9b0-8427-46de-80ae-487bb9bcee78)

标准A4（210mm×297mm）的宽度是21cm，于是计算出居中位置和右端位置：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/bd595cf3-b81a-4180-82a2-4803665b83da)

计算出的数值为厘米，在输入时带单位出入自动换算为字符数：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/f02d7c28-4f0e-4b30-9c4a-24d1291cac9e)

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/fb628072-4302-4337-8cf9-d836f43ae8e6)

然后在公式前键入“tab”：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/64a0baf8-4e82-48eb-a0e6-4fe8fb4b7022)

再在序号前二次键入“tab”即可：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/4f9a31ad-5899-456f-bd05-e52d8e7f2aba)

但是此时的交叉引用过程中会把公式整体也显示在引用处，仅引用标签和编号也无济于事：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/710ddd6f-c2af-4a3e-bd9e-3ae393efa930)

故需要将编号放置在第二行，并用到样式分隔符：“ctrl+alt+enter”使其显示在一行，如下：

enter：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/3f7cf64e-cfcb-4ea3-879d-9198823a8960)

ctrl+alt+enter：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/6bdf1995-e2cc-40fa-9154-44e9d23cf2af)

# 图片
***

## 图片清晰度显示

默认的word里插入图片会进行压缩，图片会变得不清楚，需要进行高级设置：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/ee030e79-8345-45c7-afe9-bc5607eb4dda)

而且每一份文档都得单独重新进行设置。

## 图片大小

双击图片即可直接调动图片格式，进行宽高的调整：

![image](https://github.com/Eva-Huang-23/Tips/assets/68598488/de3cbb8c-558b-43d3-b2ab-89c32b368b6f)

