### 基本类型

#### typeof
- 联合类型：用 `｜` 将多种类型组合形成与关系的类型
- 交叉类型：用 `&` 将多种类型组合形成或关系的类型

#### type 和 interface 相同点和不同点
- 相同点
    - 都可以扩展：interface 用 `extends` 扩展，type 用 `&` 交叉。如果遇到了相同名字
      不同类型的属性，interface 会报错，type 会得到 never 类型的属性
- 不同点
    - interface 可以重复定义，type 不可以重复定义

### 类型判断

#### 断言
- 前置 `<>` 语法或者后置 `as` 语法
- 非 null 断言：后置 `!` 语法

#### 类型守卫

类型守卫是指缩小类型范围
- 赋值
- 隐式转换为 false：`0`, `NaN`, `""`, `0n`, `undefined`, `null`
- typeof 运算符
    - JavaScript 数据类型：`number`, `string`, `boolean`, `bigint`, `symbol`,
      `undefined`, `null`, `object`
    - typeof 返回的数据类型：`number`, `string`, `boolean`, `bigint`, `symbol`,
      `undefined`, `object`, `function`
- in 操作符
- instanceof 操作符

### 函数

#### any, unknown, never, void

- any：当不想要类型检查的时候可以使用 any 类型，any 类型赋值之前可以访问任何属性
- unknown：当不确定具体类型的时候可以使用 unknown 类型，unknown 类型赋值之前不能
  访问任何属性
- never：当永远不会观察到具体值的时候可以使用 never 类型，never 类型的值永远不能被赋值
- void：当函数没有返回值的时候可以使用 void 类型

#### 函数重载

多个函数重载后面跟着函数实现
- 函数调用必须要使用函数重载签名，而不是函数实现签名
- 不能用函数重载代替在函数参数中使用联合类型

### 对象类型

#### 属性修改符

- 可选属性：在属性名后置`?`来表示可选
- 只读属性：在属性名前置`readonly`来表示只读。属性可写的对象可以赋值给属性只读的
  对象，但不能反向赋值，可以修改属性可写的对象来修改属性只读的对象。
- 索引签名：相应类型的属性对应相应类型的值，比如：`[index: number]: string`。可以
  用来定义其它属性，但要满足对应关系。

#### 泛型

泛型用来描述两个变量之间的关联性
- 使用类型参数描述数组中单个元素，而不是整个数组
- 尽量减少类型参数个数，一个类型参数应该出现至少两次

##### 数组

- 数组类型就是一种泛型对象，`Type[]` 只是 `Array<Type>` 的另一种形式，相似的还有
  `Map<K, V>`
- `readonly Type[]` 是 `ReadonlyArray<Type>` 的另一种形式，表示数组元素不可变

##### 元组

- 元组是一种特殊的数组，指定了元素个数和具体索引的元素类型
- 元组前置 `readonly` 表示元组元素不可变，字面值类型的元组后接 `const` 断言会被
  推断为 `readonly` 类型元组
