# Table of Contents  
* [Season 1](#season-1)  
   - [Episode 1](#episode-1)  
       * [Домашка](#Домашка)  
       * [Дополнительные материалы](#Дополнительные-материалы)

   - [Episode 2](#episode-2)  
       * [Домашка](#Домашка-1) 
       * [Дополнительные материалы](#Дополнительные-материалы-1)

   - [Episode 2.5 (Optional)](#episode-25-optional)  
       * [Домашка](#Домашка-2) 
       * [Дополнительные материалы](#Дополнительные-материалы-2)

   - [Episode 3](#episode-3)  
       * [Домашка](#Домашка-3) 
       * [Дополнительные материалы](#Дополнительные-материалы-3)

   - [Episode 4](#episode-4)  
       * [Домашка](#Домашка-4) 
       * [Дополнительные материалы](#Дополнительные-материалы-4)


# Season 1

***

## Episode 1
**Hello Type Class!** <a href="https://www.youtube.com/watch?v=zDQ7tNpjpEI&list=PL9SJrES3EGUTaiSjO-WhtcoavlnfafLik&index=1"><img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" height="18" ></a>  
### Домашка

### Дополнительные материалы

***

## Episode 2
**Let's Make a Deal with Type Class Instances.** 
<a href="https://www.youtube.com/watch?v=5aLNmqDWl4o&index=2&list=PL9SJrES3EGUTaiSjO-WhtcoavlnfafLik"><img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" height="18" ></a>  
Как организовать несколько инстансов одного и того же тайпкласса? Что такое законы и что такое полугруппа?
### Домашка

### Дополнительные материалы
[Про дырки (HKT)](https://medium.com/bigpanda-engineering/understanding-f-in-scala-4bec5996761f)

***

## Episode 2.5 (Optional)
### Домашка

### Дополнительные материалы

***

## Episode 3
**Lazy brain overflow** <a href="https://www.youtube.com/watch?v=rgXcuqZmz5I&index=3&list=PL9SJrES3EGUTaiSjO-WhtcoavlnfafLik"><img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" height="18" ></a>  
cats.Eval. Модели вычислений. Стэкобезопасность. 
Первая встреча с Foldable.
### Домашка
1. Необходимо создать свой собственный тайпкласс `Foldable` и объявить в нем три функции:
* абстрактную `foldMapLazy` с сигнатурой:
```
type LazyMonoid[A] = Monoid[Eval[A]]
def foldMapLazy[A, B: LazyMonoid](fa: F[A])(f: A => Eval[B]): Eval[B]
```

* `foldRightLazy` (реализовать через `foldMapLazy`, сигнатура должна быть как в cats)
* `foldLeft` (реализовать через `foldMapLazy`, сигнатура должна быть как в cats)

2. Создать экземпляр для typeclass из первого шага для `Stream` и реализовать `foldMapLazy`

3. Проверку, что все правильно можно сделать с помощью функций `sumWhile`, `sumN` (были во время сессии), используя typeclass из первого шага.
### Дополнительные материалы

***

## Episode 4
**To Fold Unfoldable** <a href="https://www.youtube.com/watch?v=Vr8EMl_zH2k&index=4&list=PL9SJrES3EGUTaiSjO-WhtcoavlnfafLik"><img src="https://www.youtube.com/yt/about/media/images/brand-resources/icons/YouTube_icon_full-color.svg" height="18" ></a>  
Орлята продолжают знакомство с классом типов Foldable и заодно продолжают тренировать технику стекобезопасного программирования.
### Домашка
Реализовать инстансы `Foldable` для классов `Collect` и `FlatMap` из [streams.scala](https://github.com/scala-russian/fpspeedrun/blob/run4/src/main/scala/fpspeedrun/foldables/streams.scala).

Написать класс-обертку для `String` и инстанс `Foldable` для него, позволяющие делать посимвольные свёртки строк, не пользуясь конвертацией в промежуточную коллекцию.

### Дополнительные материалы

***
