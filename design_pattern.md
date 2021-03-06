# Introduction
開始練習用 design pattern 去想程式怎麼寫

# Creation patterns

## Factory method

相似類型的物件可以有同樣的 interface, 因此可以共用一個 inferface set, 但使用不同 class 來共用, 另外也可以寫各自的 function 來複寫共有 struct 的 function

### coding of Factory method

*  從 main 開始，我要兩種槍，使用字串讓做槍的類型可以用字串切換
*  intercaseGun 則是定義 interface 來使用，並使用 gun 作為預設的 base struct
*  structGuns 則是定義不同的延伸 struct, 用以複寫不同的 function, 並用同一個 interface 包裝，就可以照字串去得到不同延伸類型了
*  最後使用 go run script/factory_method/* 測試

# Reference

*  [design-patterns/factory-method](https://refactoring.guru/design-patterns/factory-method)

# Note
