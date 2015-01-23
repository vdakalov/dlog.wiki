# Документация по библиотеке dlog

Библиотека была разработана для удобного и структурированного вывода отладочной информации в консоль.

Информация может быть представлена в виде

* [Таблицы](https://github.com/vdakalov/dlog/wiki/%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B0)
* [Дерева](https://github.com/vdakalov/dlog/wiki/%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D0%BE)
* [JSON](https://github.com/vdakalov/dlog/wiki/JSON)

Так же есть дополнительная возможность выводить в консоль информацию о времени выполнения функции или части кода.

    import "package:dlog/dlog.dart" as dlog;
    
    main() {
        
        var debug = new dlog.Time("Общий заловок");
        
        debug.checkBegin("Описание отдельной операции");
        
        /* ... участок кода, время выполнения которого нужно узнать ... */
        
        debug.checkEnd("Описание отдельной операции");
        
        // или другой способ
        debug.checkFunc("Описание функции", someFunc);
        
        debub.checkFunc("Часть кода", (){
            /* какой то код */
        });
        
        print(debug);
    }