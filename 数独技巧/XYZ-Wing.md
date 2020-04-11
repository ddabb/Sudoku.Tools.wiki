
## 技巧描述
若三个单元格的候选数满足XZ,YZ,XYZ形式，且XYZ位于XZ,YZ的共同相关格上，则XZ,YZ,XYZ的其余共同相关格不包含候选数Z。

## 出数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/AssignmentExample/%58%59%5a%2d%57%69%6e%67%2e%6a%70%67" />
 </p>

## 出数描述
R7C1,R27C2包含了4,5,7三个候选数，且R7C2位于R2C2,R7C1的共同相关格上		
所以R7C1,R27C2的共同相关格上不包含共同值7		
所以R9C2是  8		

## 出数数独特征码
869453721000921568215800439621534987407610352000200146000102803932785614100340205		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
