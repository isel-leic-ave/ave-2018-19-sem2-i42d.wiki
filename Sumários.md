Sumários

Semana 1 - Aula 1 - 18/Fev/2019
====================================
- Apresentação da disciplina
- Regras de Avaliação
- Bibliografia recomendada
- Página do Moodle

Comandos básicos da ferramenta de controlo de versões git:

> git init  
> git remote add origin https://github.com/isel-leic-ave/ave-2018-19-sem2-i41n.git  
> git pull origin master # copiar remote para local  
> git add . --all  
> git commit -m "Aula 01"  
> git push -u origin master # copiar local para remote  

- Arquitetura da Common Language Infrastructure (CLI)
  - Código _managed_ vs. código _unmanaged_
  - Metadata
  - Ambiente virtual de execução
  - Representação intermédia
  - Sistema de tipos comum
- Requisitos das plataformas de desenvolvimento e execução modernas
  - Portabilidade
  - Interoperabilidade entre linguagens
  - Serviços (_Garbage collection_, Serialização, segurança)
  - Funcionalidade (bibliotecas)
- Evolução histórica e comparação com a plataforma Java


Leitura:

- [Ecma-335 - Ecma International](https://www.ecma-international.org/publications/files/ECMA-ST/ECMA-335.pdf)
- Essential .NET: Cap. 4
- CLR via C#: Caps. 1 e 2

Semana 1 - Aula 2 e 3 - 21/Fev/2019
====================================

- _Assembly_ como unidade de distribuição; constituição dum _assembly_ e seu processamento 
- Metadata; namespace `System.Reflection`
- Constituição das tabelas de metadata; três tipos de tabelas: _definition_, _reference_, e _manifest tables_
- Exemplo: classes `Point` e `TestPoint`; ferramentas de compilação; visualização da metadata usando a ferramenta `ildasm`
- Assemblies, manifestos e Módulos
- Processamento de CIL (_Common Intermediate Language_)
  - Arquitetura (concetual) baseada em stack
  - Estado de execução
    - argumentos (tabela Args) e variáveis locais (tabela Locs)
    - stack de avaliação
- Análise do CIL presente em assemblies e módulos usando a ferramenta ILDASM (exemplo: `Point.dll` e `TestPoint.dll`)

**Exercícios**
- Resolver Exercícios 1 e 2 (ver Wiki)

Leitura:

- Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
- CLR via C#: Caps. 1 e 2


Semana 2 - Aula 4 - 25/Fev/2019
====================================

- Estudo de construções básicas da linguagem IL (programas `Branches.il`, `Loops.il`, `Methods.il`)
- Interoperabilidade entre linguagens; exemplo envolvendo as linguagens C++/CLI, C# e VB.Net
  - importância da representação intermédia, metadata, CTS (Common Type System) e dos compiladores .Net

Leitura:
    
- Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
- CLR via C#: Caps. 1 e 2


Semana 2 - Aula 5 e 6 - 28/Fev/2019
====================================

- Interoperabilidade entre linguagens; exemplo envolvendo as linguagens C++/CLI, C# e VB.Net
  - importância da representação intermédia, metadata, CTS (Common Type System) e dos compiladores .Net
- _Safe code_, _Verifier_ e ferramenta `PEVerify.exe`
  - Alteração de código CIL de assembly adicionando um inteiro ao stack de modo a que o stack fique inválido; assemblagem de ficheiros CIL usando `ilasm`
- Loader (slide 37 de `ave-01-CLI.pdf`)
- Compilação _Just-In-Time_ (slide 32 de `ave-01-CLI.pdf`)
- Modelos _unmanaged_ vs._managed_
  - Cenário 1: usando bibliotecas de ligação estáticas (lib) em C++
  - Cenário 2: usando bibliotecas de ligação dinâmica (dll) em C++
  - Cenário 3: modelo _managed_ em C#
  - Discussão dos problemas de compatibilidade binária existente nos Cenários 1 e 2
- Introdução ao estudo do _Common Type System_ (CTS)
  - Distinção entre tipos valor vs, tipos referência e valor vs. instância
- **T.P.C.** - Resolver exercícios 1 a 4 no Wiki **Exercícios**

Leitura:

- Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
- CLR via C#: Caps. 1 e 2
- [https://blogs.msdn.microsoft.com/ericlippert/2011/11/28/why-have-a-stack/](https://blogs.msdn.microsoft.com/ericlippert/2011/11/28/why-have-a-stack/)

Semana 3 - Aula 7 - 4/Mar/2019
====================================

- Aula Prática - Laboratório LS 1
  - Exercícios #1 a #3 do T.P.C.

Semana 3 - Aula 8 e 9 - 7/Mar/2019
====================================

- Continuação do estudo do _Common Type System_ (CTS)
  - manipulação de tipos referência e tipos valor
  - _Layout_ de um objecto, detalhe do cabeçalho e estrutura com informação do tipo (RTTI - _Runtime Type Information_) - ver slides 10 e 11 de `sessao_-_CTS1.pdf`
- `Object::GetType` e `System.Type` 
- Propriedades _parameter less_, automáticas (C# 3.0) e _indexers_ (_parameter full_); análise do CIL gerado
- _Reflection Object Model_
- `Type::GetMembers`, `MemberInfo` e `BindingFlags`
- `PropertyInfo`, `FieldInfo`, `MethodInfo` e `ConstructorInfo`
- **T.P.C.** - Resolver exercício 5 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods, 4.4 Metadata Extensibility

Semana 4 - Aula 10 - 11/Mar/2019
====================================

- Continuação do estudo do _Common Type System_ (CTS)
  - `Type::GetMembers`, `MemberInfo` e `BindingFlags`
  - `PropertyInfo`, `FieldInfo`, `MethodInfo` e `ConstructorInfo`
  - Definição informal de evento e _delegate_; tipo `EventInfo`
  - `Object::GetType`, `typeof`, `System.Type` e `RuntimeTypeHandle`
  - Métodos `IsSubclassOf` e `IsAssignableFrom`
  - Classe `Activator`
  - Exercícios
  - **T.P.C.** - Resolver exercício 6 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods
- CLR Via C#, Ch. 23 - _Assembly Loading_

Semana 4 - Aula 11 e 12 - 14/Mar/2019
====================================

- Carregamento dinâmico de _assemblies_
  - Métodos `Assembly::LoadFrom` e `Assembly::Load`; _probing_; _Global Assembly Cache_; método `GetTypes`
- API de Reflexão
  - _Custom Attributes_; 
  - Papel dos _custom attributes_ como forma de expressão de intenções
  - Definição de novos atributos:
    - Parâmetros de atributos com e sem nome
    - Persistência dos _custom attributes_ na metadata
  - `AttributeUsageAttribute` => restrição sobre o `target` e `AllowMultiple`
  - Comparação entre _custom attibutes_ e anotações Java
  - Inspeção de _custom attributes_ em tempo de execução
  - `IsDefined()`, `GetCustomAttribute()` e `GetCustomAttributes()`
- **T.P.C.** - Resolver exercício 7 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods, 4.4 Metadata Extensibility
- CLR Via C#, Ch. 23 - _Assembly Loading_
- [Best Practices for Assembly Loading](https://docs.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) 

Semana 5 - Aula 13 - 18/Mar/2019
====================================

- Correção do T.P.C. - Exercício sobre _custom attributes_
- Continuação do estudo do _Common Type System_ (CTS)
  - Coerção de tipos dinâmica, _down-casting_ e _side-casting_
  - Operadores `is` e `as`
  - Operadores `isinst` e `castclass`

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type

Semana 5 - Aula 14 e 15 - 21/Mar/2019
====================================

- Aula Prática - Apoio ao Primeiro Trabalho

Semana 6 - Aula 16 - 25/Mar/2019
====================================

- Aula Prática - Apoio ao Primeiro Trabalho

Semana 6 - Aula 17 e 18 - 28/Mar/2019
====================================

- Aula Prática - Apoio ao Primeiro Trabalho

Semana 7 - Aula 19 - 1/Abr/2019
====================================
- Conclusão da aula anterior: Operadores `isinst` e `castclass`
- Geração de código intermédio (em tempo de execução ou não); motivação; Modelo de objectos de `System.Reflection.Emit`: `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e `ILGenerator`
  - Exercício: Gerar em IL uma classe contendo o método `Main` que imprime `"Hello World!"`
- **T.P.C.** - Resolver exercício 8 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type
- MSDN (`System.Reflection.Emit`)

Semana 7 - Aula 20 e 21 - 4/Abr/2019
====================================

- Geração de código intermédio usando o _namespace_ `System.Reflection.Emit`
- Implementação de um _logger_ usando emissão de código IL
- `initobj` e `newobj`
- _box_ e _unbox_ (introdução)


Leitura:

- MSDN (`System.Reflection.Emit`)
- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing

Semana 8 - Aula 22 - 8/Abr/2019
====================================

- Aula Prática - Apoio ao Segundo Trabalho

Semana 8 - Aula 23 e 24 - 11/Abr/2019
====================================

- Aula Prática - Apoio ao Segundo Trabalho

Semana 9 - Aula 25 - 15/Abr/2019
====================================

- Aula Prática - Apoio ao Segundo Trabalho

Semana 11 - Aula 26 - 29/Abr/2019
====================================

- Campos `readonly` e `const`
- Passagem de parâmetros por referência `ref` e `out`
  - Exemplo de método que realiza a troca de duas _strings_
  - Detalhe das operações `ldind.ref` e `stind.ref`
- Métodos com número variável de parâmetros (keyword `params`)
- _box_ e _unbox_ (introdução)

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing

Semana 11 - Aula 27 e 28 - 2/Mai/2019
====================================

- _box_ e _unbox_ 
  - Exemplo com tipo valor implementando métodos de instância
  - Inexistência de compatibilidade binária entre dois tipos valor definidos pelo utilizador (`struct`)
  - Detalhe das operações `box` e `unbox.any`
    - Exemplo de como afetar versão _boxed_ localizada no _heap_ usando método de interface
- `Equals` vs `ReferenceEquals`
  - Análise de diferentes formas de implementar o método `Equals` e seus problemas na presença de classes derivadas.
- Implementação de igualdade em objetos e valores
  - Método `Equals` em `System.ValueType`
  - Cuidados a ter na redefinição do método `Equals`
- Cuidados a ter na redefinição do método `GetHashCode`
- **T.P.C.** - Resolver exercício 9  no Wiki **Exercícios**

Leitura:

- Essential .NET: 5.3 Equivalence vs Identity, 5.4 Boxing
- Ligações sobre os métodos `Equals` e `GetHashCode`:
  - [https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal](https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal)
  - [https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
  - [https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique](https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique)
  - [https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode](https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode)
  - [https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly](https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly)
  - [https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode](https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode)
  - [https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key](https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key)


Semana 12 - Aula 29 - 6/Mai/2019
====================================

- Cuidados a ter na redefinição do método `GetHashCode`
- Implementação de igualdade em valores
  - Método `Equals` em `System.ValueType`
- Compilação JIT, tabela de métodos e _stubs_
  - Tabela de métodos e `CORINFO_CLASS_STRUCT`
  - Tipo `System.Object` - métodos de instância virtuais (`ToString`, `Equals`, `GetHashCode` e `Finalize`) e não virtuais (`GetType`)
  - Evidenciar o `this` como o 1.º argumento passado a um método de instância
  - Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico);  
   
Leitura:

- Essential .NET: Secs. 5.3 Equivalence vs Identity
- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation


Semana 12 - Aula 30 e 31 - 9/Mai/2019
====================================

- Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico); exemplos
- Demonstração da chamada a um método da base virtual com a instrução `callvirt`, resultando num ciclo infinito
- Demonstração da verificação feita por `callvirt`
- Detalhe do código _assembly_ gerado para despacho estático (endereço do método) e despacho dinâmico (baseado em _offset_ do método)
- Atributos de métodos: `virtual`, `new` e `override`
- Exemplos do resultado do _layout_ da tabela de métodos com a utilização dos atributos anteriores
- Estudo de casos de _redefinição_ (`override`) ou "_esconder_" (`new`) de métodos => efeitos no _layout_ da tabela de métodos e resultado na chamada a esses métodos.

**Exercícios**
- Resolver Exercícios 10, 11 e 12 (ver Wiki)

Leitura:

- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do _target_)) - D. Box Sec. 6.2 Method Invocation

Semana 13 - Aula 32 - 13/Mai/2019
====================================

- Estudo de casos de _redefinição_ (`override`) ou "_esconder_" (`new`) de métodos => efeitos no _layout_ da tabela de métodos e resultado na chamada a esses métodos.
  - análise de um exemplo em C#
- Interfaces

Leitura:

- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do _target_)) - D. Box Sec. 6.2 Method Invocation
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 13 Interfaces

Semana 13 - Aula 33 e 34 - 16/Mai/2019
====================================

- Interfaces
- _Explicit Interface Method Implementation_ (EIMI)
  - Exemplos
- Introdução ao _delegates_
  - _Delegates_ em C#
- Associação de métodos a delegates
  - Métodos estáticos e de instância
- _lambda functions_
  - exemplo
- 2ª Parte da Aula: Aula de laboratório para esclarecimento de dúvidas do 3.º Trabalho

Leitura:

- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do _target_)) - D. Box Sec. 6.2 Method Invocation
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 13 Interfaces
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates

Semana 14 - Aula 35 - 20/Mai/2019
====================================

- Continuação do estudo dos delegates
  - _Delegates_ anónimos e _lambda functions_
  - _Delegates_ genéricos: `Action`, `Func`, `Predicate` e `Converter`; exemplos.
- Interfaces `IEnumerable<T>` e `IEnumerator<T>`; Tradução para IL do código `foreach` sobre um enumerável
- Interface `IDisposable`; 
- Primitiva `using`;
- Iteradores _eager_ e _lazy_; keyword `yield`

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics

Semana 14 - Aula 36 e 37 - 23/Mai/2019
====================================

- Aula de laboratório para esclarecimento de dúvidas do 3.º Trabalho

Semana 15 - Aula 38 - 27/Mai/2019
====================================

- Iteradores _eager_ e _lazy_ (conclusão); _keyword_ `yield`; aspetos de implementação de iteradores que usam construção `yield`
- Exemplos usando iteradores
- Classes `Delegate` e `MulticastDelegate`; método `object DynamicInvoke(params object[] args)`

**Exercícios**
- Resolver Exercício 13 e 14 (ver Wiki)

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics

Semana 15 - Aula 39 e 40 - 30/Mai/2019
====================================

- Continuação do estudo dos delegates
  - _Delegates_ anónimos e _lambda functions_
    - análise do código gerado quando se usa um _delegate_ anónimo dentro dum método estático
    - análise do código gerado quando se usa um _delegate_ anónimo dentro de métodos estáticos e de instância; captura de contexto
  - Co-variância e contra-variância de _delegates_
 
- **Segunda parte da aula:** Aula de laboratório para esclarecimento de dúvidas do 3.º Trabalho

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates

Semana 16 - Aula 41 - 3/Jun/2019
====================================

- Introdução ao estudo dos Genéricos
  - tipos e métodos genéricos
  - constrangimentos usando cláusula `where`
- Continuação do estudo dos Genéricos:
  - _Open_ e _closed types_
  - Tipos e métodos genéricos
  - _Delegates_ genéricos
  - Constrangimentos usando cláusula `where`
  
Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- [http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/](http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/) 
- [https://stackoverflow.com/questions/5968708/why-array-implements-ilist#](https://stackoverflow.com/questions/5968708/why-array-implements-ilist#) 
- [https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c](https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c) 

Semana 16 - Aula 42 e 43 - 6/Jun/2019
====================================

- Continuação do estudo dos Genéricos
  - Exercícios com genéricos: `PrintValuesUnder10`, `PrintValuesUnderLimit`; exercícios com _delegates_ genéricos `(TOut Converter<TIn, TOut>(TIn i, TOut, o)`, `void Predicate<T>(T t)`)
  - Implementação de genéricos na CIL
  - Tipos anuláveis (_nullable value types_); exemplos
  - Comparação de implementação de genéricos C# vs. Genéricos Java vs. _templates_ C++

- Criação e invocação de delegates em IL
- T.P.C.: Resolução do Exercício #13

- Métodos de extensão. Tipos anónimos. Tipificação implícita de variáveis locais (_keyword_ `var`). Expressões de interrogação usando LINQ (_Language Integrated Query_) e sua representação usando métodos de extensão.

- Introdução ao estudo do _Garbage Collector_; o _Heap_; organização em gerações; _root references_; Finalização de objetos; Finalização implícita (método `Finalize`)
  - Aspetos de desempenho de `Finalize`; Finalização explícita (método `Dispose`); Padrão _disposable_; método `GC.SuppressFinalize`
  - Interface `IDisposable`; libertação de recursos nativos (_unmanaged_), como _file handles_ e _BD handles_ usando `IDisposable.Dispose()`, e libertação de recursos _managed_, como memória dos objetos pelo _Garbage Collector_
  - Primitiva `using`;


Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 10 Properties
- MSDN
- [SelectMany example](https://msdn.microsoft.com/en-us/library/bb534336(v=vs.110).aspx)
- Jeffrey Richter's "CLR via C# 4th edition", Secções 21.1 e 2 Managed Heap; Secção 21.3 Special Cleanup
- [The reason why IEnumerator extends IDisposable](https://blogs.msdn.microsoft.com/kcwalina/2005/01/07/the-reason-why-ienumerator-extens-idisposable/)
