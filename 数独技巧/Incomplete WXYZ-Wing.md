
## 技巧描述
若四个单元格的候选数满足WZ,XZ,YZ,WXY形式，且WXY位于WZ,XZ,YZ的共同相关格上，则WZ,XZ,YZ的其余共同相关格不包含候选数Z。

## 出数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/AssignmentExample/%49%6e%63%6f%6d%70%6c%65%74%65%20%57%58%59%5a%2d%57%69%6e%67%2e%6a%70%67" />
 </p>

## 出数描述
R4C24,R6C13的候选数满足WZ,XZ,YZ,WXY形式。其中Z为3		
且R4C2位于R4C4,R6C13共同相关格上；R4C4,R6C13的其余共同相关格不包含候选数3		
所以R6C4是  7		

## 出数数独特征码
000040601001560204006100079607010900019600007020090816532971468978436100164258793		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
