
## 技巧描述
若五个单元格的候选数满足VZ,WZ,XZ,YZ,VWXYZ形式，且VWXYZ位于VZ,WZ,XZ,YZ的共同相关格上，则VZ,WZ,XZ,YZ,VWXYZ的其余共同相关格不包含候选数Z。

## 删数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/EliminationExample/%56%57%58%59%5a%2d%57%69%6e%67%2e%6a%70%67" />
 </p >

## 删数描述
R4C6,R56C4,R6C37包含了1,4,7,8,9五个候选数，且R6C4位于R4C6,R5C4,R6C37的共同相关格上		
所以R4C6,R56C4,R6C37的共同相关格上不包含共同值1		
		

## 删数数独特征码
893000076756080304142673859580020003429036705630000002214568937368297541975314008		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
