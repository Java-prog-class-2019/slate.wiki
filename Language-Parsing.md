# _Slate_ Language Recognition

_Slate_ lexes and parses user inputs using a tool called [ANTLR v4](https://antlr.org), which is great for a number of reasons, including the ability to redefine and alias commands with relative ease, along with effortless syntax validation.

## Defining language using ANTLR .g4 grammar files

The command language used in _Slate_ is defined in an ANTLR grammar file, which creates rules for lexing and parsing player input once compiled into source files using the ANTLR software. 

### Lexer Rules

Lexer rules define the **tokens** that can be recognized, as well as the **fragments** that make up these tokens. Fragments are essentially smaller definitions that can be used to simplify the grammar, but are not themselves counted as tokens. Essentially, a larger number of fragments reduces the number of tokens necessary in the grammar. For example, defining fragments `A : ('A'|'a')` and `B : ('B'|'b')` to be case-insensitive allows a token to be defined as `(A B)`, which is more readable than defining it as `(('A'|'a') ('B'|'b'))`  Tokens are the building block of the grammar, used to construct parser rules. In _Slate_, token recognition also plays a critical part in determining both command type and the value of user-inputted arguments.

### Parser Rules

**Parser rules** are essentially the meat of the language. Each parser rule contains a **context**, which is a sort of general structure for a rule to follow  important for use by a `Visitor` to check and validate the syntax of the user's input. 

## _Slate_ Parser Flow

Below is the procedure by which the various ANTLR tools are used to process user input and execute commands accordingly.

### Get User Input

```java 
String[] commandQueue = (sc.nextLine()).split(" && ");

for(int i = 0; i < commands.length; i++) {
        CharStream inputStream = CharStreams.fromString("~"+commandQueue[i]);
            commands[i] = parseCommand(inputStream);
        }
```

Using a `Scanner`, the user's input is recorded from the terminal. The input is split by occurrences of a double-ampersand (&&), which allows a user to input multiple commands in one line, to be completed in succession. A tilde (~) is prepended to each split String of input, in order to change the first word of user input into a valid command token. This is necessary to avoid recognizing the first token of input as simply a part of the user-defined `TEXT` token. This means that, unfortunately, the tilde becomes unusable as a component of the user's input. Tilde was chosen as it is a relatively infrequently typed character. Each inputted segment is converted into a `CharStream`, so that it can be parsed and converted into proper commands.

### Determine Command Type
```java
//Lex
SlateLexer lexer = new SlateLexer(inputStream);
lexer.removeErrorListeners();
CommonTokenStream tokenStream = new CommonTokenStream(lexer);

//Parse
SlateParser parser = new SlateParser(tokenStream);
parser.removeErrorListeners();

//Determine Command type
int type = parser.getCurrentToken().getType();
```

To determine the type of command the user has inputted, a new **lexer** is created, with the input stream generated in the previous step. The lexer is used to generate a stream of tokens that are recognized by ANTLR. A new **parser** is then created, with the token stream passed in. The very first token will be the command type, and so it can be determined using the parser's built in token retriever and type recognizer. 

The built-in ANTLR error listeners have been disabled for the purposes of _Slate_, as a custom recognition error message is preferable.

### Retrieve Command Context
```java
static HashMap<Integer, Context.ContextInterface> contextMap = new HashMap<Integer, Context.ContextInterface>();
static{
    contextMap.put(SlateParser.SAY, new Context.SayContext());
//etc...
```
```java
//Interface for context hashmap, gets ParserRule Context without opening it.
interface ContextInterface {
public ParserRuleContext open(SlateParser parser);
}

//SAY
static class SayContext implements ContextInterface {
   @Override
   public ParserRuleContext open(SlateParser parser) {
        return parser.saycomm();
   }
}
//etc...
```
```java
//Get context
ParserRuleContext context = contextMap.get(type)!=null?contextMap.get(type).open(parser):null;
```

The context, or syntax requirements of a command are retrieved using a `HashMap` that pairs each type constant from the parser with objects that implement a context interface. These objects contain an `open()` method, which is used to actually open the context as active for the parser. It is important to use the context objects, as a `HashMap` cannot store a method directly inside of itself. The context is then opened by getting the context associated with the leading token's type, and opening it, if it is not `null`. Otherwise, the command is sent to be validated with a `null` context.

### Command Validation and Execution
```java
//If command is valid, execute it.
if (comm.validate()) {
    comm.execute();
}
```
#### Validation
```java
//Validate User Input
public boolean validate(){

    //If Valid Command, check syntax
    if(context!=null) {
        visitor.visit(context);

        //Returns true if no errors found
        if (context.exception == null){
            return true;
        }

        //Display Error Message
        printUsage();
        return false;
    }

    //Display Error Message
    System.out.println("Hmm... I don't know how to do that. For a list of commands and their usages, I should type help.");
    return false;
}
```

Command syntax is validated using a built-in ANTLR `Visitor`, which visits the context and determines if the input meets the necessary requirements. If the visitor finds a token recognition error, the context's exception will be updated accordingly. Otherwise, the context's exception remains `null`. Therefore the input is valid, so we return true and send the command off to be executed. If the command context is not null and therefore valid, but there is a syntax error, and therefore a recognition exception, the appropriate usage for the command is shown to the user. If the context is null, and therefore the user has not specified a valid command, the suggestion to view the help section is displayed. Both of these cases return false, blocking the command's execution.

#### Execution
```java
//Link types to commands
HashMap<Integer, CommInterface> commandMap = new HashMap<Integer, CommInterface>();

commandMap.put(SlateParser.SAY, new SayCommand((context.getToken(SlateParser.TEXT,0))!=null?(context.getToken(SlateParser.TEXT,0)).getText():null));
//etc...

//Execute Proper Command                                                                          n
CommInterface command = commandMap.get(type);
command.execute();
```
```java
//SAY
class SayCommand implements CommInterface{

    String data;

    SayCommand(String data){
        this.data = data;
    }

    @Override
    public void execute(){

        //Print message
        System.out.println(data);
    }

    @Override
    public Object getData(){
        return data;
    }
}
```
_Slate_ commands, once they pass the syntax check, are sent to be executed. The proper command object is selected from a `HashMap`, and is executed according to the data the player enters. <br>

The
```java
(context.getToken(SlateParser.TEXT,0))!=null?(context.getToken(SlateParser.TEXT,0)).getText():null
```
ternary operator is added in order to make sure that commands that do not require a TEXT token can be constructed successfully without causing an error when constructing the commands that do.

For more on commands, a well as their usages, see the commands page of this wiki.