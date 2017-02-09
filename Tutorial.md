Writing RProgN
==============

At its core, RProgN is just a really fancy subset of Reverse Polish Notation.
```
2 2 +
```
Gives 4, like an obedient little calculator.

[Try it online!](https://tio.run/nexus/rprogn#@2@kYKSg/f8/AA "RProgN – TIO Nexus")

However, there is a lot of extra added power, making it completely turing complete and golfable.
```
4
2 4 1
{
	[ 4 ^
}
:
```
Calculates 4 ^ 4 ^ 4 ^ 4, using a for loop.

[Try it online!](https://tio.run/nexus/rprogn#@2/CZaRgomDIVc3FGQ1kxHHVcln9/w8A "RProgN – TIO Nexus")

```
function
	`input local =
	0 'isaprime' local =
	1 input sqrt 2 for
		input \ %
		0 ==
		isaprime or 'isaprime' local =
	end
	1 isaprime -
end `isprime =
```
Makes a new function "isprime", which gets the primacy of the number.

[Try it online!](https://tio.run/nexus/rprogn#bYw5DoAgFERr/immMVYmorbcxELjkvxEQQHPjwsujd3My5sJ46Y7z0aTaFgvm8dkunaCIpEjZdculuch/ahE1NxqPQqMxpIQEdVIjpxDqRPdUxj7@zPo/jp7tIwOgoZdrIpIlrgbyeqN1UtD2AE "RProgN – TIO Nexus")

The complexity of RProgN is quite obviously apparent.

## Concepts
All RProgN is made up of "Words", with two exceptions. Strings, and ZSSs.
By default, a word is any amount of continuous non-whitespace. `12` is a word that pushes "12" to the reg stack, and `+` is a word that adds two values. Words are always functions which are implicitly called, which makes up the basis of the syntax. As for how values and memory is handled, there are two ways RProgN can store data. The first, is the Reg Stack, the second, is the Mem.
The Reg Stack is where most functions take input, and place their output. The Reg Stack can store any type of Data, but usually just Numbers and Strings, sometimes Stacks.
The Mem on the other hand is a conceptual table, when `=` is invoked, data is stored to it in the form of another function. It can then be called via the word that was used to store it.
```
13 "PushThirteen" =
PushThirteen
```
The above code works like so.

 * 13 is pushed to the Reg Stack.
 * "PushThirteen", the literal string, is also pushed to the reg stack.
 * = is called, which sets the word "PushThirteen" to a function that pushes 13 to the reg stack. both the 13 and the "PushThirteen" were popped from the Reg Stack in doing this.
 * PushThirteen is then called, which puts 13 back on the RegStack.

[Try it online!](https://tio.run/nexus/rprogn#@29orKAUUFqcEZKRWVSSmpqnpGDLhcz//x8A "RProgN – TIO Nexus")

## Numbers

Numbers are fairly simple, and are Dynamically processed words. `13` is the number thirteen, `0xA3` is `163`, (The hex value of A3), and `1e3` is `1000`.

Although, numbers like this are still treated like Words, so `12 13 = 13` will result in `12` being on the stack, and `12 13 = 0xD` will still correctly put `13` onto the reg stack.

[Try it online!](https://tio.run/nexus/rprogn#@29opGBorGALIgq4DCpcFAr@/wcA "RProgN – TIO Nexus")

## Strings

Strings are, as seen in the above programs, one of the few exceptions to the Words rule, they're also handled a little funny.
Any word that contains either a " or a ', will be treated as a string. Then, the two parts are paired. This may be a bit confusing. The below are all identical strings.
```
"Hello, World! How are you?"
"Hello, "World!" How are you?"
'Hello, 'Wor'ld! How are you?'
"Hello,"' World! How are you?'
```
And of course, all of those strings push `Hello, World! How are you?` to the stack.

Strings aren't words, they're an exception. There is no way to change the behaviour of these strings, `"a" '"h"' = "h"` will still push the string `h` to the stack, even though mem now sees `"h"` as `"a"`.

The Exception to the Exception, is the usage of ` `` ` at the start of a word. This is a dynamic word, which pushes the related string to the stack. ` ``Hello!` pushes the string `Hello!`. ` `` `` ` will push a single `\``. And like Numbers, these _can_ have their behaviour reassigned.

[Try it online!](https://tio.run/nexus/rprogn#@6/kkZqTk6@jEJ5flJOiqOCRX66QWJSqUJlfaq@koKBQwAVToARRoYSmpIBLHapAHahAHd0MdYQJSurYLAEp4EoIzs9NBTISgkuKMvPSixUK/v8HAA "RProgN – TIO Nexus")

## Arithmatic, Basic Functions

General navigation of the stack and math is fairly simple. Below are some of the fundemental functions worth knowing

* `+` Adds two things. Normally numbers, with strings, it will usually concatenate them, unless they're numbers. Also works on Stacks and Functions in strange ways. Experiment.
* `-` Subtracts two things. Works will less things than `+`, but is still fairly powerful.
* `*` Just like a `+`, but multiplies things. A number and a string will repeat the string, a number and a function will make another function that does it that many times. Once again, works on stacks and things, Play around.
* `/` Divides, use your imagination here.
* `^` A to the power of B.
* `%` A mod B
* `.` Concatenates two things. Relyably concatenates strings, `1 2 .` produces 12, etc.
* `//` Integer Division. Like the regular `/`, but with whole numbers. The same as `/ floor` 
* `floor` Speak of the devil, takes the integer part of a number.
* `_` also floor.
* `ceil` Rounds the number up.
* `\ ` Swaps the top two values of the stack. Fairly useful, as you can imagine. 
* `(` Starts defining a freeform stack. Essentailly just clears the reg stack.
* `)` Finishes defining a freeform stack. Will restore the reg stack, and push the current contents of the reg stack as a new stack.

[Here's a full list](https://tehflamintaco.github.io/Reverse-Programmer-Notation/CommandTable.html)

## I/O

### Explicit

One can explicitly push a line from STDIN using the `read` command. This will eventually return `nil`, when there is nothing left of STDIN.

As for writing to STDOUT explicitly, the function `p` will print the stringified version of the top of the stack, followed by a newline. `w` is the same, without the trailing newline.

### Implicit

RProgN will, after processing has finished, pop and print every value on the reg stack, until empty. All but the last value will have a newline appended.

Also, any values passed to the command line will defaultly be on the Reg Stack.

## Sugar

For most words, there are words that are Synonymous with it. The function `floor` can also be written as `_`, `char` can be `c`, and much more. Redefining one of these words will not effect their sugar, and visa versa. `"DoNothin'" "char" = 65 c` Still pushes an `A` to the regstack. Although, by default, RProgN sees all sugar identically.

## Functions, Flow of Control

Functions are the "Safest" method of Flow of Control, and by safest I do just mean the other methods are buggy and make me sad.
```
function
	do some things
end
```
The above snippit shows the definition of an anonymous function (Which is pushed to the reg stack). `function` and `end` are just words, which happen to do some meta things. The code between the `function` and the `end` is stored, and the `end` is skipped past.
As the anonymous function is, basically, just another var, it can be assigned to a word and implicitly called later.
```
function
	"Hello, World!" p
end
"DoHello" =

DoHello
DoHello
DoHello
```
The above script stores a function which prints `Hello, World!` which is then run 3 times, which prints:
```
Hello, World!
Hello, World!
Hello, World!
```

[Try it online!](https://tio.run/nexus/rprogn#@59Wmpdckpmfx8Wp5JGak5OvoxCeX5SToqikUMCVmpfCpeSSDxZXUrDl4oKy0en//wE "RProgN – TIO Nexus")

For convenience, `{` and `}` are sugar for `function` and `end`, which is nice and clean.


As for Flow of Control, they are words that act on Anonymous Functions.


```
true  { "The value was true" p } ?
false { "The value was true" p } { "The value was false" p } ?
```
The above code is a demonstration of the `?` (If) function.
As can be seen, it takes a value, (Truthy or Falsey), a Function, and Optionally another function. If the value is truthy, then it will run the first function. Otherwise, it will run the second one, if provided.

[Try it online!](https://tio.run/nexus/rprogn#@19SVJqqoFCtoBSSkapQlpgD5JUnFiuAhJUUChRqFey50hJzilPxKcGQAuuAav//HwA "RProgN – TIO Nexus")

The other flow of control functions are:

* : (For), Takes three numbers (A Min, A Max, and an Incrementer), and a function. It then, from the min to the max, increasing by the incrimenter, runs the function again and again, each time pushing the iterator value to the reg stack. EG. `0 9 1 { p } :` prints all numbers `0` to `9`. [Try it online!](https://tio.run/nexus/rprogn#@2@gYKlgqFCtUKBQq2D1/z8A "RProgN – TIO Nexus")
* ; (While), Takes an initial turthy or falsey value, and a function. If the initial value is truthy, it will keep running the function until the top of the reg stack isn't truthy. `{ } ;` Clears the reg stack of truthy values, and `1 { 1 p 1 } ;` keeps printing `1`. [Try it online!](https://tio.run/nexus/rprogn#@2@oUK1gqFAAxLUK1v//AwA "RProgN – TIO Nexus")

There are more functions which take functions as input, and act just like the flow of control ones, however they've a more unique usage.

## Truthyness

A value is Truthy, assuming one of the following paramaters is matched

* It's a number, that is not `0`
* It's a boolean, that is `true`
* It's a string, that is not `""`
* It's a function.
* It's a stack.

Everything else is considered Falsey.

[Try it online!](https://tio.run/nexus/rprogn#@2@ooKioUMBlAKGUIlMTM5SgbCitoaDkqFBckpicrVCeWZIBZJampSkpaMJkoYxqhVow4/9/AA "RProgN – TIO Nexus")

## Zero Space Segments

In the interest of golfiness, ZSSs exist.
Any word, even those that are otherwise strings, that is prefixed with `~` will treated as if it is a bunch of individual words.

So `~22+` executes as `2 2 +`.

Strings, like usual, offer unique behavoir in a ZSS. `~"Hello"p` executes as `"Hello" p`, And \` pushes the letter that follows it. Meaning `~\`hp` executes as `\`h p`.

[Try it online!](https://tio.run/nexus/rprogn#@19nZKRdwFWn5JGak5OvBGQlZBT8/w8A "RProgN – TIO Nexus")

With our Combined Knoweldge, we can golf down otherwise absurdly large functions.
```
0 9 1
function
	[ '*' 10 rep p
end
:
```
Can be golfed down to:
```
~091{[`*tmp}:
```
Which can FURTHER be golfed down to
```
~t{t`**}*C
```
All of which print a 10 by 10 grid of asterisks.

[Try it online!](https://tio.run/nexus/rprogn#@2@gYKlgyJVWmpdckpmfx8UZraCupa5gaKBQlFqgUMCVmpfCZcXFpa4OZHPVGVgaVkcnaJXkFtQiBEuqSxK0tGq1nP//BwA "RProgN – TIO Nexus")

**You now understand the basics of RProgN.**