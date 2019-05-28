# Exercício 01
Instalar o Visual Studio 2017 em INGLÊS

# Exercício 02
Escrever o código C# correspondente ao programa IL [ex1.il](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%202/ex1.il)

# Exercício 03
Considere a definição da classe [Program](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%203/Prog.il) em _Common Intermediate Language_ (CIL). Indique e justifique (descrevendo o que faz cada um dos métodos), o _output_ resultante da execução do programa. Para consultar o significado das operações IL siga este [link](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.bge?view=netframework-4.7.2).

# Exercício 04
Considere o código fonte em [Sum.cs](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%204/Sum.cs). Compile para `.exe`.
  - Usando o `ildasm`, grave o código intermédio de `Sum.exe` em `Sum.il`
  - Abra o `Sum.il` num editor de texto e analise o código intermédio.
  - No método `SumTwo` presente em `Sum.il`, duplique a instrução `ldarg.0` de maneira a que o argumento no índice 0 seja carregado duas vezes para o _stack_ de avaliação.
  - Comente a linha com o código `.maxstack 2`
  - Recompile o _assemly_ usando a ferramenta `ilasm.exe`
    - `ilasm Sum.il /EXE /OUTPUT=Sum2.exe`
  - Execute a nova aplicação
  - Verifique a nova aplicação com o `peverify.exe` e analise o resultado

# Exercício 05
Escreva a classe `Student` com os seguintes membros:
  - propriedades _get/set_ (o _setter_ é privado): `string Name`, `int Number`
  - Construtores: `Student()`, `Student(int nr, string name)`

Realize um programa de teste que cria objetos `Student` e imprime a sua informação na consola. Realize um programa que faz introspeção (usando o _namespace_ `System.Reflection`) à classe `Student`; deve obter o representante do tipo (`typeof(Student`)) e de seguida apresentar na consola todos os membros públicos (propriedades e construtores) definidos no tipo `Student`.

# Exercício 06
O método `GetAssembly(Type t)` de `Assembly` ([Assembly.GetAssembly(Type t)](https://msdn.microsoft.com/en-us/library/system.reflection.assembly.getassembly(v=vs.110).aspx)) retorna um representante do componente (`Assembly`) onde foi definido o tipo `t`. Usando este método e ainda o `GetTypes()` implemente a função utilitária `List<Type> GetDerivedTypesOf(Type t)` que retorna uma lista com todos os tipos que estendam direta ou indiretamente de `t`.

# Exercício 07
Considere a classe `Student` presente em [Exercicio7.cs](https://github.com/isel-leic-ave/ave-2018-19-sem2-i42d/blob/master/Exercicios/Exercicios/Exercicio7.cs). Implemente a classe `ValidatorAttribute` (presente em [ValidatorAttribute.cs](https://github.com/isel-leic-ave/ave-2018-19-sem2-i42d/blob/master/Exercicios/Exercicios/ValidatorAttribute.cs)) que corresponde ao atributo aplicado à propriedade `Nr`. Além de escrever esta classe, complete também a classe `NumberValidator` de acordo com a sugestão de implementação presente nos comentários da classe.

# Exercício 08

> 1. class Sammy : Attribute { public int Nr { get; set; } }  
> 2. [Sammy(Nr = 71)] class Game { }  
> 3. [Sammy(Nr = App.Foo())] class Deal { }  
> 4. public class App {  
> 5. &nbsp;&nbsp;public static int Foo() { return 17; }  
> 6. &nbsp;&nbsp;static void Main() {  
> 7. &nbsp;&nbsp;&nbsp;&nbsp;typeof(Game).GetCustomAttribute<Sammy>().Nr = 19;  
> 8. &nbsp;&nbsp;&nbsp;&nbsp;Console.WriteLine(typeof(Game).GetCustomAttribute<Sammy>().Nr);  
> 9. &nbsp;&nbsp;}  
> 10. }

Para a definição dada de `Sammy`, `Game`, `Deal` e `App`:  
a) __ a instrução da linha 3 dá erro de compilação.  
b) __ a instrução da linha 8 retorna 71.  
c) __ a instrução da linha 7 lança uma excepção.  
d) __ a instrução `(new Sammy()).Nr = 15;` dá erro de compilação.

# Exercício 09

> interface IBean {  
> &nbsp;&nbsp;void Set(int v);  
> &nbsp;&nbsp;int Get();  
> }   
> struct S : IBean {   
> &nbsp;&nbsp;public int x;   
> &nbsp;&nbsp;public void Set(int v) { this.x = v; }  
> &nbsp;&nbsp;public int Get() { return this.x; }  
> }

Dadas as variáveis `s` e `i` definidas pelas expressões: `S s = new S(); IBean i = s;`  
a) __ A execução de `((IBean) s).Set(11); Console.WriteLine(s.x);` tem o _output_ 11.  
b) __ A execução de `((S) i).Set(11); Console.WriteLine(i.Get());`  tem o _output_ 11.  
c) __ A execução de `s.x = 11; Console.WriteLine(i.Get());` tem o _output_ 11.  
d) __ A execução de `s.Set(11); Console.WriteLine(i.Get());` tem o _output_ 11.

# Exercício 10

Com as classes do espaço de nomes `Reflection.Emit`...  
(a) ____ é possível acrescentar métodos a classes já existentes.  
(b) ____ é possível acrescentar novos tipos num assembly existente.  
(c) ____ é possível gerar mais do que uma definição de um tipo no presente _assembly_ dinâmico.  
(d) ____ é possível usar um tipo gerado num _assembly_ dinâmico mesmo que não se guarde a referência para a instância de `Type` na altura da geração.  

# Exercício 11

> class​ ​ R ​ { ​ public​ ​ int​ i; }  
> struct​ ​ V ​ { ​ public​ ​ int​ i; }  
> ... ​ public​ ​ static​ ​ void​ Main() {  
> &nbsp;&nbsp;R ​ r = ​new​ ​R();  
> &nbsp;&nbsp;R ​ r2 = ​new​ R();  
> &nbsp;&nbsp;V ​ v = ​new​ V();  
> &nbsp;&nbsp;V ​ v2 =​ new​ ​ V ​ ();  
> &nbsp;&nbsp;Console​.WriteLine(v.Equals(v));  
> &nbsp;&nbsp;Console​.WriteLine(v.Equals(v2));  
> &nbsp;&nbsp;Console​.WriteLine(object.ReferenceEquals(v, v));  
> &nbsp;&nbsp;Console​.WriteLine(r.Equals(r));  
> &nbsp;&nbsp;Console​.WriteLine(r.Equals(r2));  
> }  

Relativamente ao código acima...  
a) ___ ... são realizadas duas operações de​ _box_ ​e o resultado é: `true`, `true`​, `true`, `true`, `false`.  
b) ___ ... são realizadas cinco operações de​ _box_ resultantes das chamadas a​ `WriteLine(object)​`.  
c) ___ ... são realizadas quatro operações de _box_ e o resultado é: ​`true`, `true`​, `false`,​ `true`, `false`.  
d) ___ ... é possível eliminar algumas operações de​ _box_ ocorridas em ​`Main`​ sem alterar o código de​ `Main`​ e sem alterar a categoria de​ `R`​ e​ `V`, mas fazendo outras alterações ao código apresentado.  

# Exercício 12

> class A {  
> &nbsp;&nbsp;public virtual void Foo() { }  
> }  
> class App {  
> &nbsp;&nbsp;void Main() {  
> &nbsp;&nbsp;&nbsp;&nbsp;A a = new A();  
> &nbsp;&nbsp;&nbsp;&nbsp;a.Foo();  
> &nbsp;&nbsp;}  
> }  

Para a instrução `a.Foo()` o compilador de C# gera: `ldloc.0 callvirt instance void A::Foo()`  
Alterando a definição de `Foo` para:  
a) ___ `public void Foo(){}` o compilador gera: `ldloc.0  
call instance void A::Foo()`  
b) ___ `public void Foo(){}` o compilador gera: `call instance void A::Foo()`  
c) ___ `public static void Foo(){}` e `a.Foo();` alterada para `A.Foo();` o compilador gera: `ldloc.0  
call void A::Foo()`  
d) ___ `public static void Foo(){}` e `a.Foo();` alterada para `A.Foo();` o compilador gera: `call void A::Foo()`

# Exercício 13

Escreva em IL o código do construtor e do método `InvokeAll` da classe `B`.

> delegate object Func(int p);  
> abstract class A {  
>&nbsp;&nbsp; 	protected Func Handlers { get; set; }  
>&nbsp;&nbsp; 	protected int MaxNumHandlers { get; set; }  
>&nbsp;&nbsp; 	protected A(int maxNumHandlers) {  
>&nbsp;&nbsp;&nbsp;&nbsp; 		this.MaxNumHandlers = maxNumHandlers;  
>&nbsp;&nbsp; 	}  
> }   	
> class B : A   
> {  
>&nbsp;&nbsp; 	public B() : base(10) { Handlers = Bundle; }  
>&nbsp;&nbsp; 	private object Bundle(int p) { return p; }  
>&nbsp;&nbsp; 	public object InvokeAll(object parameter) {  
>&nbsp;&nbsp;&nbsp;&nbsp; 		return Handlers((int)parameter);  
>&nbsp;&nbsp; 	}  
> }  	


# Exercício 14

Acrescente à interface `IEnumerable<T>` suporte para a operação _lazy_ genérica `Chunk`, que recebe uma sequência de `T` e produz uma nova sequência de sequências de `T` (i.e. `IEnumerable<IEnumerable<T>>`) obtida separando a sequência fonte de acordo com o predicado passado a `Chunk` (e.g. `v => v % 2 == 0`). Ou seja, o último elemento de cada subsequência satisfaz o predicado, sendo que os anteriores elementos não. As sequências deverão ser _lazy_.

> int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };  
> IEnumerable<IEnumerable<int>> chunked = numbers.Chunk(v => v % 2 == 0);  
> foreach (IEnumerable<int> s in chunked) {  
> &nbsp;&nbsp;	Console.WriteLine(String.Join(",", s));  
> }  
> Output:  
> 1,2  
> 3,4  
> 5,6  
> 7,8  
> 9,10  


