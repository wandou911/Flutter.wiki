
1 [The parameter can't have a value of 'null' because of its type in Dart](https://stackoverflow.com/questions/64560461/the-parameter-cant-have-a-value-of-null-because-of-its-type-in-dart)

给页面传值 

`TodosScreen({Key key, @required this.todos}) : super(key: key);`

改为

`TodosScreen({Key? key, required this.todos}) : super(key: key);`
