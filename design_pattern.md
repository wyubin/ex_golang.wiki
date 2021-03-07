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

## Abstract Factory

算是在多個 Factory 中間又加了一層來分開不同的工廠也可以共用一樣的物件, 有點像是2x2 的物件對應方式

### coding of Abstract Factory

*  也是先用 main 去寫出最後需要的界面
*  先用 gunFactory.go 寫出主界面，makeBullet, makeBase
*  再用 bullet.go base.go 寫出這兩種產品會有的屬性
*  最後分別用 ak47.go 及 musket.go 這兩個抽象的工廠把 makeBullet, makeBase 寫出來

# Reference

*  [design-patterns/factory-method](https://refactoring.guru/design-patterns/factory-method)
*  [how-to-write-packages-in-go](https://www.digitalocean.com/community/tutorials/how-to-write-packages-in-go)

# Note
