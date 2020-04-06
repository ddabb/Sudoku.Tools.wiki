
## 技巧描述
若三个双候选单元格的候选数满足XZ,YZ,XY形式，且XY位于XZ,YZ的共同相关格上，则XZ,YZ的其余共同相关格不包含候选数Z。

## 出数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/AssignmentExample/%58%59%2d%57%69%6e%67%2e%6a%70%67" />
 </p>

## 出数描述
R8C5,R7C68构成xy-Wing		
R7C8,R8C5共同影响区域不能为8		
所以R8C7是  6		

## 出数数独特征码
860035900700068351530074020070810530005307100183540200020650703057400002010700495		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
