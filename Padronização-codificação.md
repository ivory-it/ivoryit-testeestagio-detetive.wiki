A padronização de codificação atendem às seguintes finalidades:

- Criar uma aparência consistente para o código, para que os desenvolvedores possam se concentrar no conteúdo e não no layout;
- Permitir que os desenvolvedores entendam o código com mais rapidez, fazendo suposições com base na experiência anterior;
- Facilitar a cópia, a alteração e a manutenção do código de forma rápida e prática.

# **Nomenclatura e Nomeação**
- **Idioma codificação:** Português;
- PascalCase ou camelCase?

| Identificador | Formatação | Exemplo |
| ---------------- | ------ | ----------------- |
| Namespace        | Pascal | System.Drawing    |
| Classe           | Pascal | ArquivoExecutavel |
| Propriedade      | Pascal | TamanhoArquivo    |
| Método           | Pascal | ObterNome         |
| Parâmetro        | Camel  | nomeArquivo       |
| Variáveis locais | Camel  | nomeArquivo       |
| Enum	           | Pascal | NivelErro         |
| Constante        | Pascal | MaximoInteiro     |
| Interface	   | Pascal | IDisposable (Sempre prefixado I) |

- Não utilize abreviações;
- Quando na utilização de acrônimos, utilize Pascal case ou camel case para acrônimos de mais de dois caracteres, exemplo: `HtmlBotao` ou `htmlBotao`. Entretanto, acrônimos de apenas dois caracteres utilizem maiúsculas: `System.IO` em vez de `System.Io` e `System.Web.UI` em vez de `System.Web.Ui`.


# **Layout**
- Tabulação(4 espaços em branco);
- Gravar apenas uma instrução por linha;
- Gravar apenas uma declaração por linha;
- Adicione pelo menos uma linha em branco entre as definições de método e de propriedade;
- Use parênteses para criar cláusulas em uma expressão para deixar claro as comparações que estão sendo realizadas;
- Não utilizar espaço entre o nome do método e os parênteses `(`;
- Não utilizar espaço entre o parêntesis e o primeiro parâmetro;
- Após vírgula, sempre utilizar um espaço.


## **Utilização das Chaves**
- A abertura e fechamento do bloco de declarações devem estar em novas linhas;
- Sempre utilizar chaves para as declarações, nunca utilizar declarações sem as chaves, mesmo declarações de uma única linha

**✓ Dentro do padrão**
``` csharp
if (variavelBooleana)  
{
    // Suas declarações aqui.
}
```

**X Fora do padrão**
``` csharp
if (variavelBooleana) {     
    // Suas declarações aqui.
}

if (ativo) i++; 

if (ativo)          
    i++;
```


#**Comentários**
- Coloque o comentário em uma linha separada, não no final de uma linha de código;
- Comece o texto do comentário com uma letra maiúscula;
- Termine o texto do comentário com um ponto final;
- Insira um espaço entre o delimitador de comentário (//) e o texto do comentário;
- Não crie blocos de asteriscos formatados em torno dos comentários.

**✓ Dentro do padrão**
``` csharp
// Comentário.
var nome = "nome";
```

**X Fora do padrão**
``` csharp
var nome = "nome"; //comentário

/**************
 * Comentário *
 **************/
var idade = 35;
```


#**Manipulando string**
##**Interpolação**
Use a interpolação de cadeia de caracteres para concatenar cadeias de caracteres curtas, desta forma temos um código de leitura fácil.

**✓ Dentro do padrão**
``` csharp
var nome = "Thiago";
var sobreNome = "Resende";
var mensagem = $"Olá, me chamo {nome} {sobreNome}";
```

**X Fora do padrão**
``` csharp
var nome = "Thiago";
var sobreNome = "Resende";
var mensagem = string.Format("Olá, me chamo {0} {1}", nome, sobreNome);
```

##**Contatenação em loops**
Para acrescentar cadeias de caracteres em loops, especialmente quando você estiver trabalhando com grandes quantidades de texto, use um objeto `StringBuilder`.

**✓ Dentro do padrão**
``` csharp
var numeros = new StringBuilder();
for (var i = 0; i < 10; i++)
{
    numeros.Append(i);
}
```

**X Fora do padrão**
``` csharp
var numeros = "";
for (var i = 0; i < 10; i++)
{
    numeros += i;
}
```


#**Variáveis Locais Tipadas Implicitamente**
##**Declaração**
Use a digitação implícita(var) para variáveis locais quando o tipo da variável for óbvio do lado direito da atribuição ou quando o tipo exato não for importante.

**✓ Dentro do padrão**
``` csharp
var var1 = "string";
var var2 = 27;
var var3 = Convert.ToInt32(Console.ReadLine());
```

**X Fora do padrão**
``` csharp
var var4 = Pessoa.ObterNome();
```

**X Fora do padrão**
Não crie variáveis que o nome possua o seu tipo.
``` csharp
var htmlString = Console.ReadLine();
```

##**Declaração em loops**
Use a digitação implícita para determinar o tipo da variável de loop nos loops `for` e `foreach`.

**✓ Dentro do padrão**
``` csharp
for (var i = 0; i < 10; i++)
{
    ...
}

var pessoas = List<string>();
foreach (var pessoa in pessoas)
{
    ...
}
```

**X Fora do padrão**
``` csharp
for (int i = 0; i < 10; i++)
{
    ...
}

var pessoas = List<string>();
foreach (string pessoa in pessoas)
{
    ...
}
```