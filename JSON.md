Вывод в консоль данных в формате json. Так как в Dart json состоит из простых Map и List объектов, класс Json работает с Map и List объектами вложенными друг в друга в любых комбинациях.

## Использование

    import "package:dlog/dlog.dart" as dlog;
    import "dart:convert";
    
    String source = '[{"name": "Сергей", "age": 18, "roles": ["Администрацтор", "Разработчик"]}]';
    
    main() {
    
      var json = JSON.decode(source),
          debug;
    
      debug = new dlog.Json(title: "Пользователи", data: json);
      print(debug);
    
    
      debug = new dlog.Json();
      debug.title = "Максимальная длина строки 5";
      debug.data = json;
      
      // null - для снятия ограничения
      debug.maxStringLen = 5;
      print(debug);
    
    
      debug = new dlog.Json();
      debug.title = "Пользовательские парсеры";
      debug.data = json;
      
      // пользовательский парсер для типа int.
      // по умолчанию для всех типов парсер такой "(data) => data.toString()"
      // парсеры для типов List, Map и String будут проигнорированы
      debug.parsers["int"] = (num) => "$num лет";
      print(debug);
    
    }
    
Результат

    Пользователи
    [
      0: {
        name: "Сергей",
        age: 18,
        roles: [
          0: "Администратор",
          1: "Разработчик"
        ]
      }
    ]
    
    Максимальная длина строки 5
    [
      0: {
        name: "Серге...",
        age: 18,
        roles: [
          0: "Админ...",
          1: "Разра..."
        ]
      }
    ]
    
    Пользовательские парсеры
    [
      0: {
        name: "Сергей",
        age: 18 лет,
        roles: [
          0: "Администратор",
          1: "Разработчик"
        ]
      }
    ]