[Predicate](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/Predicates/Articles/pSyntax.html)

### 使用谓词
使用谓词来匹配某个特定的对象，或者从一个对象集中筛选出一个更小的集合。
1. 可以将谓词作为获取请求的一部分来使用。
```
let request = NSFetchRequest<Person>() request.entity = Person.entity()
request.fetchLimit = 1
request.predicate = NSPredicate(format: "age == 32") let result = try! context.fetch(request)
if let person = result.first {
print("\(person.name) is \(person.age) years old")
}
```
2. 可以直接使用谓词的 evaluate(with:) 方法来筛选对象。
```
let predicate = NSPredicate(format: "age == 32") if predicate.evaluate(with: person) {
print("\(person.name) is 32 years old") } else {
print("\(person.name) is not 32 years") }
```

### 谓词Tips
- 可以使用 BETWEEN 谓词来检测一个值是否位于一个闭合区间内，比如
1 BETWEEN { 0 , 33 }
- 在可选类型属性上使用不等于来匹配的那些谓词中，我们需要明确地添加 %K != nil:
- 在两个日期上做相等比较的时候，只有当两个浮点值完全相等的时候这两个日期才算相等的原因。因此通常来说，检查日期是否处于某个区间内才是更恰当的做法
- 为了能够让 Core Data 知道字符串是 ASCII 编码的，我们必须要在比较 操作符之后使用 [n] 这个字符串选项。

### 合并多个谓词
1. 我们不希望重 复已经存在的那些逻辑，而是将现有的谓词合并起来，那么我们可以使用 NSCompoundPredicate 来实现，它支持三个逻辑操作符 - AND，OR，和 NOT
2. 如果需要一个现有谓词的否定谓词，那么我们可以使用 NSCompoundPredicate(notPredicateWithSubpredicate:) 这个方法来实现

### 常量谓词
- 可以使用格式字符 YES 和 NO 以及相应的 TRUEPREDICATE 和 FALSEPREDICATE 来创建 常量谓词。也可以使用 NSPredicate(value:) 这个构造函数来创建常量谓词

### 子查询
- 子查询有点像一个递归的获取请求，不过所有子查询都是 在 SQLite 中直接执行的，所以相对来说性能更高
```
let predicate = NSPredicate(
format: "(SUBQUERY(%K, $x, $x.%K >= %lu).@count == 0)", #keyPath(City.residents), #keyPath(Person.age), 36)
```


