
## 技巧描述
若四个单元格的候选数满足WZ,XZ,YZ,WXYZ形式，且WXYZ位于WZ,XZ,YZ的共同相关格上，则WZ,XZ,YZ,WXYZ的其余共同相关格不包含候选数Z。

## 出数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/AssignmentExample/%57%58%59%5a%2d%57%69%6e%67%2e%6a%70%67" />
 </p>

## 出数描述
R2C8,R1C157包含了2,4,5,8四个候选数，且R1C7位于R2C8,R1C15的共同相关格上		
所以R2C8,R1C157的共同相关格上不包含共同值4		
所以R1C9是  7		

## 出数数独特征码
000109030190700006300286001581472003900568002600391785700915008210007050050020000		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
