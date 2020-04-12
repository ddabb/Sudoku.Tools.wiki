
## 技巧描述
若五个单元格的候选数满足VZ,WZ,XZ,YZ,VWXY形式，且VWXY位于VZ,WZ,XZ,YZ的共同相关格上，则VZ,WZ,XZ,YZ的其余共同相关格不包含候选数Z。

## 删数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/EliminationExample/%49%6e%63%6f%6d%70%6c%65%74%65%20%56%57%58%59%5a%2d%57%69%6e%67%2e%6a%70%67" />
 </p >

## 删数描述
R127C4,R9C56的候选数满足VZ,WZ,XZ,YZ,VWXY形式。其中Z为6		
且R7C4位于R12C4,R9C56共同相关格上；R12C4,R9C56的其余共同相关格不包含候选数6		
		

## 删数数独特征码
080051700010027540570930002425700000708002056601500027060005000150000200847200095		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
