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

