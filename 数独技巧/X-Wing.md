
## 技巧描述
若候选数a在特定两行，只出现在特定两列，且这四个候选数位于4个宫内，则这两行两列的其余单元格中不包含候选数a；		
若候选数a在特定两列，只出现在特定两行，且这四个候选数位于4个宫内，则这两行两列的其余单元格中不包含候选数a；		


## 出数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/AssignmentExample/%58%2d%57%69%6e%67%2e%6a%70%67" />
 </p>

## 出数描述
R19C14的7构成X-Wing		
所以R1C7不能为7		
所以R3C7是  7		

## 出数数独特征码
050092000200508900900106025395467218621859473487001596500904002049003057002015049		


## 删数示例

<p align= "center" >
 <img src = "/ddabb/Sudoku.Tools/blob/master/Images/EliminationExample/%58%2d%57%69%6e%67%2e%6a%70%67" />
 </p >

## 删数描述
R28C29的8构成X-Wing		
所以R9C2不能为8		
		

## 删数数独特征码
000300100500401090001028600090800001008017002010040800004085000300102040002634000		

该文件由[AutoGenWiki.cs](https://github.com/ddabb/Sudoku.Tools/blob/master/Sudoku.GenWiki/AutoGenWiki.cs)自动生成
