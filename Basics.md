### Kotlin
Kotlin is a statically-typed programming language that runs on the Java virtual machine and also can be compiled to JavaScript source code or use the LLVM compiler infrastructure. Its primary development is from a team of JetBrains programmers

### **Difference between var and val**
var is variable, you can reassign value.
val is constant, once value is assigned it can not be changed like final in java
For example <br />
`var name:String=null`<br />
`val batch:String=null` // can not change once assigned<br />
`override fun onCreate(savedInstanceState: Bundle?) {`<br />
        `super.onCreate(savedInstanceState)`<br />
       `name="Siddhant"`<br />
`}`<br />

### **String Concatinate**
now we can use string concatination with different way also<br />
`var name="Siddhant"`<br />
`println("My name is $name")`<br />

for object - we can't directly print student.name value,it gives hash value of student<br />
`var student=Student()`<br />
`println("my name is ${student.name}")`<br />