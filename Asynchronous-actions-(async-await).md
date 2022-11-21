# asynchronous

_adjective_
> not occurring at the same time

That covers it, right? 🤪 

---

## Analogy to something we know

We've all done minishell! Yay. Fun project. There was some asynchronicity involved there as well. 
You tell a program to read from a file and print it to STDOUT (or in this case, a PIPE), and then another program to count the amount of lines
```bash
cat file.txt | wc -l
``` 
The `wc` command will only have something to do once `cat` has been done writing the file contents to its output. (try not to think too much about what actually happens with forking and waitpid etc)

Consider this piece of pseudo-javascript: (some functions might be made up, so nothing here might actually work)

```js
const fs = new FileReader(); // {1}
const fileContents = fs.readFile("file.txt"); // {2}
console.log("Amount of lines in file: " + fileContents.split("\n").length()); // {3} (split on newlines and get size of this newly created array)
```

Line 2 here, with the logic from our C background, would be "blocking". The program (if this were C) would halt execution at that point until the whole file has been read, and only then continue to line 3.

In many cases, this might not be the desired behaviour. There is probably more in our javascript file that we want the javascript interpreter to start doing, not just have the webpage stop here, wait for a minute to have some big file be read, and only then continue. 

So they came up with the concept of "promises". Basically "I will do the thing. And I promise that I'll tell you when I'm done." _"Done" here can mean two things. It can be a "successful done" and an "unsuccessful done" (also known as an error 😜)_

The old syntax for this is with a "callback style promises".
```js
let promise = new Promise(function(resolve, reject) {
  // executor (the producing code)
});
```
When this promise object is created it immediately starts to execute it's "executor" part. 
Here is an example that would do the first thing from the bash example from above:
```js
let promise = new Promise(function(resolve, reject) {
    const fs = new FileReader();
    const fileContents = fs.readFile("file.txt");
    if (fileContents.error == true) {
        reject(new Error("file could not be read");
    } else {
        resolve(fileContents);
    }
});
```

You could see this new Promise thing as what we would do with fork/waitpid, or maybe a thread is created, although this is probably not what actually happens inside of javascript _(and no, I don't wanna go and find out how it actually is handled in js)_

Currently nothing happens with the result of the file. Because we need to look at what they call "Consumers". (things that "consume" a promise):
- then _(most used, afaik)_
- catch _(never seen this before, but this is for when you're _only_ interested in errors)_

Imagine this piece of code continues from the previous piece:
```js
promise.then(count_lines_and_log);

function count_lines_and_log(value) {
    result => console.log("Amount of lines in file: " + value.split("\n").length()),
    error => console.log(error)
}
```

This promise.then() thing "registers" a new piece of code that is waiting for this promise to resolve. The "result" and "error" part are arguments to this `then` function. The value of these arguments are [arrow function expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). (kinda like passing function pointers)

So now, in our javascript, things will be executed, some "big job" (or time consuming task, like fetching an external resource) is put into a promise, and we register a callback to be resolved once this job is done.

---

Why go through all this and eventually use something else? Because I think this style is easier to learn and understand then async/await, but I might be biased for having used promises in this way before async/await was supported.

With async/await, some of the promise stuff is "hidden". 
It mostly works inside of functions. You can put the "await" keyword before a function call (while assigning the result of that function to a variable, and when the function returns a promise-like object). 
This will basically do an `promise.then(result => var = value);` kind of thing. The "big" problem async/await solves is [promise chaining](https://javascript.info/promise-chaining)
We can now almost fully go back to the very first javascript example, just adding 1 "await".
```js
async getNumLinesInFile(filename) {
    const fs = new FileReader();
    const fileContents = await fs.readFile(filename);
    return (fileContents.split("\n").length());
};
printNumLines(filename) {
    console.log("Amount of lines in file: " + getNumLinesInFile());
}
printNumLines("file.txt");
```

If javascript would allow us to look at "compiled" code (javascript is not a compiled language, but bare with me..). It would look something like this:
```js
printNumLinesAndPrint(filename) {
    const fs = new FileReader();
    let promise = new Promise(function(resolve, reject) {
        return (fs.readFile(filename);
    }).then(
        result => console.log("Amount of lines in file: " + value.split("\n").length()),
        error => console.err(error)
    ); 
}
printNumLines("file.txt");
```
_(put in one function for now because my brain can't figure out how to split it in promise form..)_

---

# When to use async/await or promises

** does not matter too much which one you use. The async/await one is just achieving exactly the same thing as with a promise, it is just designed to be "easier to write" (or to abstract even more what is actually happening.. which I guess is high-level languages their strength anyway..)

Definitely use it any time you fetch a resource. Any http call should be a promise. That also means any database connection query things (or anything that goes through a Service!)

If we would have to calculate something very difficult it could also be in a promise. But I don't really know if this will happen in this project. But if we would have 1 million users on our platform, and we would have to calculate who has the widest spread in connections, that could also be a promise (i think that would be some kind of NP problem, so would take a long time)


---

resources:
- [javascript.info about async/await](https://javascript.info/async-await)
- [MDN page about async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN page about await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)